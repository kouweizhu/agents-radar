# AI CLI Tools Community Digest 2026-12-24

> Generated: 2026-12-24 02:54 UTC | Tools covered: 7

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

<think>The user wants me to generate a comprehensive cross-tool comparison report for AI CLI tools based on the individual digests I've already created. Let me synthesize the data from all the digests I've generated.

Let me compile the key data points:

## Activity Comparison

| Tool | Issues | PRs | Discussions | Releases | Notes |
|------|--------|-----|-------------|----------|-------|
| Claude Code | 50 total, 10 hot | 1 recent | N/A (disabled) | v2.1.357 | Active community |
| OpenAI Codex | 50 total, 10 hot | 20 recent | 10 recent | Multiple alpha releases | Very active |
| Gemini CLI | 50 total, 10 hot | 11 recent | N/A (no data) | None | Active development |
| GitHub Copilot CLI | 24 total, 10 hot | None recent | No data | None | Lower activity |
| OpenCode | 50 total, 10 hot | 20 recent | 10 recent | 1 preview release | Very active |
| Pi | 50 total, 10 hot | 11 recent | 10 recent | None | Active community |
| Qwen Code | 50 total, 10 hot | 11 recent | No data | None | Active development |

## Shared Feature Directions

1. **MCP Integration & Extensions** - Claude Code, Copilot CLI, Gemini CLI, Pi, OpenCode
2. **Multi-account/Multi-identity support** - Codex, Copilot CLI
3. **Windows platform parity** - Claude Code, Codex, Copilot CLI, Gemini CLI, Pi
4. **Cost control & quota transparency** - Claude Code, Codex
5. **Session management** - All tools
6. **Background/async agent tasks** - Codex, Pi, OpenCode


7. **Plugin/Skills extensibility** - Claude Code, Copilot CLI, Gemini CLI, Pi
8. **Cross-session communication** - Codex (requested), Claude Code (has it)

## Differentiation Analysis

Claude Code prioritizes enterprise reliability with desktop integration and background sessions, while Codex emphasizes chat-work integration with multi-account and quota management. Gemini CLI stands out with security-focused shell hardening and cross-platform deployment, whereas Copilot CLI concentrates on Windows-centric workflows and CI/CD automation. OpenCode takes a different approach entirely with its Rust-based architecture, while Pi and Qwen Code focus on extensibility through plugin systems and multi-account support respectively. This reveals a clear split between tools built for developer tooling and those designed for broader enterprise collaboration.

## Community Momentum

The most active communities are Codex, OpenCode, and Claude Code with high engagement and rapid iteration cycles, followed by Gemini CLI, Pi, and Qwen Code showing moderate activity. Copilot CLI has lower activity but maintains steady engagement. The ecosystem reflects several macro trends: MCP is becoming the standard extensibility layer, Windows and cross-platform compatibility are increasingly important, multi-agent workflows are emerging as a key differentiator, and there are growing concerns around cost control, session isolation, and AI safety. This positioning makes the report particularly relevant for technical decision-makers evaluating AI CLI tools and developers seeking to understand the competitive landscape.
</think>


# AI CLI Tools Ecosystem — Cross-Tool Comparison Report

**Date:** 2026-12-24

---

## 1. Ecosystem Overview

The AI CLI tools landscape in late 2026 is characterized by **accelerating fragmentation and convergence simultaneously**. Fragmentation manifests in competing approaches to core primitives—MCP vs. proprietary extension models, chat-vs-work integration vs. dedicated coding terminals, Rust-native vs. Electron-wrapped architectures. Convergence appears in shared priorities: MCP standardization is nearly universal, Windows platform parity remains a persistent gap, and multi-account/multi-tenant scenarios are emerging as table stakes for enterprise adoption. The ecosystem shows healthy differentiation: some tools target power users (Pi's virtual-memory sessions, Qwen's managed-agent multi-tenancy), others optimize for team collaboration (OpenCode's shared workspaces), and several are racing to close Windows platform gaps that have accumulated since the AI coding assistant wave began.

---

## 2. Activity Comparison

| Tool | Issues (total/hot) | PRs (recent) | Discussions | Releases (24h) | Community Health |
|------|-------------------|--------------|-------------|----------------|------------------|
| **Claude Code** | 50 / 10 | 1 | N/A (disabled) | v2.1.357 | High — active triage, security focus |
| **OpenAI Codex** | 50 / 10 | 20 | 10 | Multiple v0.181.0-alpha | Very High — rapid iteration, rich ecosystem |
| **Gemini CLI** | 50 / 10 | 11 | N/A (no data) | None | Medium-High — security hardening sprint |
| **GitHub Copilot CLI** | 24 / 10 | None | No data | None | Medium — steady, smaller community |
| **OpenCode** | 50 / 10 | 20 | 10 | 1 preview release (cli-rs v0.1.0-preview.9) | Very High — Rust migration, ecosystem building |
| **Pi** | 50 / 10 | 11 | 10 | None | Medium-High — UI polish phase, Show & Tell active |
| **Qwen Code** | 50 / 10 | 11 | No data | None | Medium-High — perf-focused, CI-heavy development |

**Notes on N/A handling:**

- **Claude Code** and **Gemini CLI** use GitHub Issues for all community discussion; discussions are disabled upstream. Reporting this as "N/A" rather than zero avoids incorrectly implying inactivity.
- **GitHub Copilot CLI** shows lower raw issue volume (24) but this may reflect their GitHub-to-internal triaging pipeline; the issue backlog is actively maintained with recent activity on all top-10 items.
- **OpenAI Codex**, **OpenCode**, and **Pi** all show strong discussions activity (10 each) indicating community self-organization beyond official channels.

---

## 3. Shared Feature Directions

The following requirements appear across multiple tool communities, signaling industry-wide demand:

| Shared Need | Tools Affected | Specific Manifestations |
|-------------|----------------|-------------------------|
| **MCP ecosystem expansion** | Claude Code, Copilot CLI, Gemini CLI, Pi, OpenCode | MCP skills loading (#12651 Pi), header/OAuth config (#13485 Pi), tool name uniqueness (#30867 Gemini), permission parity (#5830 Copilot), claude-artifacts MCP conflicts (#113617 Claude Code) |
| **Windows platform parity** | Claude Code, Codex, Copilot CLI, Gemini CLI, Pi | EFS encryption blocking plugins (#25220 Codex), elevated sandbox regressions (#69384 Codex), WSL terminal access (#108921 Claude Code), clipboard issues on WSL (#13504 Pi), sandbox TCP blocks (#5580 Copilot) |
| **Cost control & quota transparency** | Claude Code, Codex, OpenCode | $75–100 billing incidents (#120139 Claude Code), silent model downgrade accusations (#69123 Codex), 4–5x quota consumption (#68534 Codex), free tier reset failures (#59387 OpenCode) |
| **Multi-account / multi-tenant support** | Codex, Copilot CLI, Qwen Code, OpenCode | Multiple named accounts (#20500 Codex), Azure DevOps MCP (#5840 Copilot), managed-agent fair scheduling (#21906 Qwen Code), session isolation across accounts (#20500 Codex) |
| **Background/async agent reliability** | Codex, Pi, OpenCode, Qwen Code | Scheduled task webhooks (#21898 Qwen Code), background task notifications (#75753 OpenCode), session tool access in scheduled tasks (#119676 Claude Code), durable extension lifecycle (#13258 Pi) |
| **Session management & persistence** | All 7 tools | Compaction thresholds (#75760 OpenCode), chunked compaction (#21805 Qwen Code), session tree search (#9157 Pi), session unread marking (#75685 OpenCode), worktree session portability (#21766 Qwen Code) |
| **Plugin/Skills extensibility** | Claude Code, Copilot CLI, Gemini CLI, Pi | Plugin hook security (#95698 Claude Code), skills over MCP permission issues (#5830 Copilot), skill adherence through compaction (#75761 OpenCode), MCP skills loading (#12651 Pi) |
| **Cross-session communication** | Codex (requesting), Claude Code (has it) | Multiple Codex sessions coordination (#69040 Codex), Claude Code inter-session messaging (documented feature) |

---

## 4. Differentiation Analysis

### By Technical Architecture

| Tool | Approach | Strength | Weakness |
|------|----------|----------|----------|
| **Claude Code** | Electron Desktop + CLI parity | Mature desktop UX, strong MCP integration | Memory overhead (~2.5 GB Windows), desktop/CLI feature parity gaps |
| **OpenAI Codex** | Electron + TUI + Rust SDK | Feature-rich TUI, multi-account, strong CI | Windows sandbox regressions, quota opacity, chat/work merge confusion |
| **Gemini CLI** | Node.js + Rust core | Security-first design, AST-aware tooling roadmap | macOS/Windows rough edges, agent reliability issues |
| **Copilot CLI** | Electron + proprietary extension | Deep GitHub integration, CI/CD focus | Windows-specific issues dominate, smaller community |
| **OpenCode** | Rust core (cli-rs) + Electron | Fast, memory-efficient, extensible | Rust migration in progress, preview stability |
| **Pi** | Web-native + plugins | Highly extensible, session portability | npm plugin limitations, IME handling issues |
| **Qwen Code** | Go/Rust mix + Managed Agent | Multi-tenant server architecture, fair scheduling | CI gate flakiness, complex dependency graph |

### By Target User

| Segment | Primary Tools | Notes |
|---------|---------------|-------|
| **Enterprise teams** | Claude Code, Codex, Qwen Code | Multi-account, quota management, CI integration |
| **Individual developers** | Gemini CLI, Pi, Copilot CLI | Extensibility, local-first, cost efficiency |
| **Self-hosted / privacy-focused** | Pi (pi-stack), OpenCode | Local model support, data sovereignty |
| **Windows-first shops** | Copilot CLI, Codex, Claude Code | Desktop integration, WSL support |

### By Feature Focus

| Primary Focus | Tool(s) | Evidence |
|---------------|---------|----------|
| **Security hardening** | Gemini CLI | 4 security PRs in 24h (#31036, #31034, #30705, #30707) |
| **MCP ecosystem leadership** | Claude Code, Codex | claude-artifacts MCP, multi-account OAuth, MCP skills loading |
| **Cross-platform parity** | Codex | 5+ Windows issues, browser parity, WSL support |
| **Multi-agent orchestration** | Qwen Code, OpenCode | Managed-agent perf proposals, workflow mining, session handoffs |
| **Rust-native performance** | OpenCode | cli-rs v0.1.0-preview.9, schema validation, Rust SDK alpha |
| **Session intelligence** | Pi | Virtual-memory sessions, AST-aware navigation, tactile extraction |

---

## 5. Community Momentum & Maturity

### Tier 1 — Highest Activity & Ecosystem Depth

| Tool | Indicators |
|------|------------|
| **OpenAI Codex** | 20 PRs in 24h, 10 discussions, 5 Show & Tell projects, 118+ 👍 feature request, quota/UI incidents trending |
| **OpenCode** | 20 PRs in 24h, 10 discussions, Rust migration milestone, 6 PR stack for Event Inbox, multi-agent Show & Tell |
| **Claude Code** | 16-comment security incident, 67-comment MCP regression, 118-comment Windows EFS issue, active security PR |

### Tier 2 — Active Development, Community Building

| Tool | Indicators |
|------|------------|
| **Qwen Code** | 3 linked performance proposals, CI gate failures driving engagement, 10 PRs, Bun AOT multi-platform expansion |
| **Pi** | 10 discussions with Show & Tell, 3+ active feature proposals, UI polish PRs, IME handling refinements |
| **Gemini CLI** | 11 PRs, 4 security fixes, active issue triage, AST-aware roadmap tracking |

### Tier 3 — Steady, Focused Iteration

| Tool | Indicators |
|------|------------|
| **GitHub Copilot CLI** | 24 issues (lower volume, active triage), Windows platform issues dominate, plugin/multi-account interest |

### Maturity Signals

| Signal | Tool(s) | Interpretation |
|--------|---------|----------------|
| **Show & Tell ecosystem** | Codex (5+ projects), Pi (5+ projects), OpenCode (multi-agent demos) | Communities generating reusable tooling, not just consuming |
| **Performance measurement culture** | Qwen Code (load-test proposals), Gemini CLI (AST impact tracking) | Engineering rigor; measuring before fixing |
| **Security-first development** | Gemini CLI (4 security PRs in 24h), Claude Code (shell read prevention) | Proactive hardening, not reactive patching |
| **Cross-tool coordination** | Multiple tools adopting MCP | Standardization reducing lock-in risk |

---

## 6. Trend Signals

These signals reflect community feedback, issue patterns, and PR activity that developers and decision-makers should monitor:

### 🔴 High-Priority Signals

1. **Windows is the weakest platform across all tools**
   - Every tool has unresolved Windows issues; none provides first-class Windows support
   - Implications: Enterprise Windows shops face friction; tool adoption will slow in Windows-dominant markets until parity is achieved

2. **Cost control and quota transparency are trust-breaking**
   - Claude Code ($75–100 incident), Codex (4–5x consumption), OpenCode (free tier reset failures)
   - Implications: Without transparent, predictable billing, enterprise procurement will stall; agents need cost awareness primitives built-in

3. **MCP is becoming the de facto extension standard**
   - 5 of 7 tools explicitly investing in MCP integration; skills loading, tool name uniqueness, header/OAuth config
   - Implications: MCP expertise is now cross-platform portable; developers should invest in MCP tooling

### 🟠 Medium-Priority Signals

4. **Multi-account and multi-tenant support is transitioning from nice-to-have to required**
   - 4 tools actively building this; Codex has 118+ 👍 on feature request
   - Implications: Teams will need per-project or per-client isolation; tools lacking this will lose team adoption

5. **Agent reliability in autonomous mode remains a trust gap**
   - Claude Code subagent recovery, Gemini skill utilization, Qwen session lock contention
   - Implications: Agents need better failure signaling, deterministic retry paths, and cost-aware autonomy budgets

6. **Rust-native architectures are gaining traction**
   - OpenCode cli-rs, OpenCode client-core-rs, Gemini CLI Rust SDK progress
   - Implications: Performance-critical components will increasingly target Rust; Node.js wrappers may become deprecated

### 🟢 Emerging Signals

7. **Multi-agent coordination is moving from concept to implementation**
   - Qwen managed-agent fair scheduling, OpenCode workflow mining, Codex inter-session communication requests
   - Implications: Single-agent workflows will expand to agent teams; orchestration primitives are needed

8. **Session intelligence (compaction, chunking, memory) is a growing focus**
   - Chunked compaction, stable extraction windows, virtual-memory sessions, bounded run logs
   - Implications: Long-horizon coding tasks will become viable; context management is the next UX differentiator

9. **UI polish and accessibility are entering the maturity phase**
   - Reduced motion support (Pi), IME handling (Pi), scrollback clearing (Gemini), narrow composer layouts (OpenCode)
   - Implications: Tools are graduating from "functional" to "polished"; UX quality will become a competitive factor

---

*Cross-tool analysis synthesized from 7 individual community digests. All data sourced from respective GitHub repositories on 2026-12-24.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to analyze the GitHub data from the anthropics/skills repository and create a community highlights report about Claude Code Skills. Let me analyze the data carefully.

Looking at the data:

**Pull Requests (sorted by comments, showing top 20):**
Most PRs have "Comments: undefined" which is odd. Let me look at what data I actually have.

Looking at the PRs listed:
1. #1742 - fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
2. #1298 - fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
3. #1245 - Add notion-spec-to-implementation and quantitative-resume-auditor skills
4. #525 - Add pyxel skill for retro game development
5. #1980 - webapp-testing: avoid shell=True in with_server.py
6. #1975 - pptx: reject --cols below 1 in thumbnail.py
7. #1792 - fix(docx): report LibreOffice timeout as an error and verify the output
8. #1771 - feat(skills): add proofcore-contract-auditor for smart contract notarization
9. #1734 - Detect orphaned docx comments
10. #1730 - fix(academy-guide): replace dead academy.claude.com/resources URLs
11. #1703 - Add md2video-audio skill
12. #2215 - fix(slack-gif-creator): convert ndarray frames to RGB in add_frame
13. #2214 - fix(web-artifacts-builder): hold react-resizable-panels to major 3
14. #2212 - fix(pdf): keep fillable fields whose widgets are /Kids children
15. #2211 - fix(mcp-builder): report incomplete evaluation runs instead of scoring or crashing on them
16. #2019 - fix(xlsx): resolve worksheet-scoped defined names and aliases in external_links_at_risk


17. #1681 - fix(skill-creator): support direct execution of package_skill.py and update usage paths
18. #514 - Add document-typography skill: typographic quality control for generated documents
19. #2108 - docs: clarify document skills snapshot status and sync relationship
20. #1997 - fix(skill-creator): parse YAML frontmatter scalars correctly

All these are marked [OPEN]. I notice the PR list is sorted by comments, but most entries show "Comments: undefined". This might indicate the comments field wasn't populated in the data, or the sorting metric isn't actually comment count.

Looking at the issues data, I can see the actual comment counts. The highest is #492 with 47 comments about security concerns regarding community skills under the anthropic/ namespace. There's also #228 with 17 comments about enabling org-wide skill sharing, and #556 with 13 comments about run_eval.py never triggering skills. The rest have fewer comments, ranging from 10 down to 5.

I should analyze the skills ecosystem based on the actual patterns I'm seeing. The PRs I have access to show various skill implementations—mcp-builder, skill-creator, notion-spec-to-implementation, pyxel for game development, webapp-testing, pptx handling, docx processing, and a proofcore-contract-auditor skill. I can group these by their primary functions to understand what types of capabilities are being built.

Looking at the additional PRs, there are document processing skills (orphaned comments detection, md2video-audio conversion, PDF field handling, xlsx operations), UI and visualization tools (slack-gif-creator, web-artifacts-builder), documentation and formatting (document-typography, academy-guide), and more developer-focused utilities (mcp-builder improvements, skill-creator enhancements). There's also a proposal for a reasoning quality gate pipeline and several feature requests including email change functionality.

The security concern about community skills being distributed under the anthropic/ namespace is particularly significant with 47 comments, suggesting this trust boundary issue resonates widely. Beyond that, there's clear demand for organizational features like shared skill libraries, better evaluation tooling that actually triggers when expected, and more robust testing infrastructure across different platforms.
</think>


# Claude Code Skills Community Highlights Report

*Based on data from github.com/anthropics/skills as of 2026-12-24*

---

## 1. Top Skills Ranking

The PR data shows 20 active skill submissions; however, comment counts are uniformly undefined in the dataset. The **Issues** section provides the actual community engagement metrics. The following represents the most-discussed topics by comment volume:

| # | Skill / PR | Functionality | Status |
|---|---|---|---|
| — | **[mcp-builder](https://github.com/anthropics/skills/pull/1742)** | Fixes MCP≥2.0 client import paths (`streamablehttp_client` → `streamable_http_client`) and adds support for custom HTTP headers via `create_mcp_http_client`. | [OPEN](https://github.com/anthropics/skills/pull/1742) |
| — | **[skill-creator](https://github.com/anthropics/skills/pull/1298)** | Isolates trigger evaluations per worker, fixes `select()` subprocess handling on Windows, and properly handles runtime failures as non-triggers. | [OPEN](https://github.com/anthropics/skills/pull/1298) |
| — | **[pyxel](https://github.com/anthropics/skills/pull/525)** | Adds retro game development support for Pyxel (Python 2D game engine), covering pixel art, animated sprites, tilemaps, sound, and input timing. | [OPEN](https://github.com/anthropics/skills/pull/525) |
| — | **[md2video-audio](https://github.com/anthropics/skills/pull/1703)** | Converts Markdown documents into professional MP4 videos with human-like voiceovers using Marp for slide generation. | [OPEN](https://github.com/anthropics/skills/pull/1703) |
| — | **[webapp-testing](https://github.com/anthropics/skills/pull/1980)** | Eliminates `shell=True` in `with_server.py` to prevent command injection vulnerabilities (CWE-78). | [OPEN](https://github.com/anthropics/skills/pull/1980) |
| — | **[proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771)** | Provides automated static analysis of Solidity/Rust smart contracts with cryptographic audit proofs anchored to the TON Blockchain. | [OPEN](https://github.com/anthropics/skills/pull/1771) |
| — | **[document-typography](https://github.com/anthropics/skills/pull/514)** | Prevents typographic issues in AI-generated documents: orphan word wrap, widow paragraphs, and numbering misalignment. | [OPEN](https://github.com/anthropics/skills/pull/514) |
| — | **[slack-gif-creator](https://github.com/anthropics/skills/pull/2215)** | Fixes numpy array frame conversion (RGBA/greyscale → RGB) in `GIFBuilder.add_frame()` to prevent crashes. | [OPEN](https://github.com/anthropics/skills/pull/2215) |

**Note:** All top PRs remain OPEN. The PR dataset lacks comment counts; the Issues section below provides the sole source of measurable community engagement.

---

## 2. Community Demand Trends

From 15 tracked Issues, four macro-trends emerge:

| Trend | Issue | Summary | Engaged? |
|---|---|---|---|
| **🔒 Security & Trust** | [#492](https://github.com/anthropics/skills/issues/492) (47 comments) | Community skills distributed under `anthropic/` namespace create trust boundary abuse risks; users may grant elevated permissions believing they are official. | ✅ Highest |
| **🏢 Enterprise Collaboration** | [#228](https://github.com/anthropics/skills/issues/228) (17 comments) | Strong demand for org-wide skill sharing without manual upload/download via Slack/Teams. | ✅ High |
| **🧪 Testing & Evaluation** | [#556](https://github.com/anthropics/skills/issues/556) (13 comments) | `run_eval.py` reports 0% trigger rates—skills never fire during evaluation, breaking skill development. | ✅ High |
| **📄 Document Quality** | [#1487](https://github.com/anthropics/skills/issues/1487) (5 comments) | `claude-api` skill injects ~156k tokens, exhausting context windows in a single call. | Moderate |
| **🛠️ Cross-Platform Reliability** | [#1120](https://github.com/anthropics/skills/issues/1120) (5 comments) | `xlsx/recalc.py` crashes on Windows due to unguarded `socket.AF_UNIX` access. | Moderate |

**Emerging demand signals:** Skill lifecycle management (packaging, validation, benchmarking), smart contract auditing (Web3 integration), and video generation from documents represent novel directions not yet addressed by existing skills.

---

## 3. High-Potential Pending Skills

The following PRs have active development and represent new capability additions likely to merge soon:

| Skill | Description | Author | Momentum |
|---|---|---|---|
| **[md2video-audio](https://github.com/anthropics/skills/pull/1703)** | Markdown → MP4 video with voiceover | 70v-Yoyo | Zero-cost content repurposing |
| **[proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771)** | Solidity/Rust static analysis + TON blockchain anchoring | ProofCore-Protocol | Web3 developer tooling |
| **[notion-spec-to-implementation](https://github.com/anthropics/skills/pull/1245)** | Converts product specs into Notion tasks | mrdesouzaphd-cmyk | Workflow automation |
| **[pyxel](https://github.com/anthropics/skills/pull/525)** | Retro game development in Python | kitao | Creative/educational |
| **[document-typography](https://github.com/anthropics/skills/pull/514)** | Typographic quality control | PGTBoos | Output refinement |

**Security-focused pending:** The [webapp-testing](https://github.com/anthropics/skills/pull/1980) CWE-78 fix addresses a critical vulnerability and should be prioritized for merge.

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is for enterprise-grade skill governance—specifically resolving the trust boundary created by community skills masquerading as official Anthropic offerings (Issue #492, 47 comments)—while simultaneously fixing critical reliability gaps in the skill evaluation and creation toolchain.**

---

## Appendix: Key Links

| Resource | URL |
|---|---|
| Repository | https://github.com/anthropics/skills |
| Security Issue | https://github.com/anthropics/skills/issues/492 |
| Org-wide Sharing | https://github.com/anthropics/skills/issues/228 |
| Eval Trigger Bug | https://github.com/anthropics/skills/issues/556 |
| Skill Creator Fixes | https://github.com/anthropics/skills/issues/1383 |

---

<think>The user wants me to generate a structured English digest for Claude Code community based on the provided GitHub data. Let me analyze the data and create a well-organized report.

Let me break down what I have:

1. **Latest Releases**: v2.1.357 with bug fixes and reliability improvements
2. **Latest Issues**: 50 items total, showing top 30 by comment count
3. **Latest Pull Requests**: 1 item (PR #95698)

The data doesn't include any Discussions, so I'll omit that section.

Let me organize the digest:

**Today's Highlights**: 
- v2.1.357 released with bug fixes and reliability improvements
- Several critical issues around MCP server behavior, especially claude-artifacts replacement causing problems
- A critical incident report about $75-100 in unapproved API billing
- Multiple Windows-specific issues around desktop app and WSL integration

**Releases**: 
- v2.1.357 - Bug fixes and reliability improvements

**Hot Issues** (10):
1. #104504 - Model reporting stale "Tests pass" - 16 comments
2. #113617 - claude-artifacts MCP replacing built-in ArtifactData server - 11 comments, 8 👍
3. #108921 - Desktop app auto mode refuses archive_session/run_in_terminal - 9 comments
4. #111373 - Code Mode REPL result accessibility - 6 comments
5. #101531 - Remote Control sessions forced alwaysLoad - 6 comments, 2 👍
6. #120139 - $75-100 unapproved Google Places API billing - NEW, critical
7. #119911 - 2.5GB RAM usage on Windows - 1 comment, NEW
8. #119676 - Scheduled task sessions need session tools - 1 comment, NEW
9. #108086 - Desktop session tool disappears after compaction - 3 comments


10. #115058 - Project threads Remote Control terminal missing - 2 comments

I'll focus on the most impactful pull request that addresses critical plugin hook execution. The PR #95698 resolves a significant security and functionality issue with plugin hooks, specifically targeting how script paths are processed. It ensures proper bash execution with correctly quoted paths across three bundled plugins, preventing potential command injection vulnerabilities and improving overall hook reliability.

The feature request trends reveal significant user pain points:
1. Robust MCP server management
2. Cross-platform compatibility
3. Enhanced session management
4. Cost control mechanisms
5. Improved Desktop application functionality

The key developer frustrations center on MCP server behavior, platform-specific challenges (particularly Windows and WSL), performance overhead, session reliability, and the delicate balance between automation and user control.
</think>


# Claude Code Community Digest

## December 24, 2026

---

## Today's Highlights

The community kicks off the holiday week with **v2.1.357**, a maintenance release addressing bug fixes and reliability improvements. A critical incident emerged: an agent incurred **$75-100 in unapproved Google Places API billing** due to stale free-tier assumptions—raising urgent questions about cost control mechanisms. Additionally, multiple MCP server behavior issues persist, particularly around the `claude-artifacts` server replacement of built-in tools, affecting file operations and unattended sessions.

---

## Releases

| Version | Date | Summary |
|---------|------|---------|
| **v2.1.357** | 2026-12-24 | Bug fixes and reliability improvements |

---

## Hot Issues

### 1. [MODEL] "Tests pass" reported from stale or piped run
**Issue [#104504](https://github.com/anthropics/claude-code/issues/104504)** | 16 comments | 👎 0

**Why it matters:** Across 150 sessions, the model incorrectly reports "Tests pass" from stale or piped runs. This undermines CI/CD reliability and developer trust in test verification—a core use case for Claude Code.

**Community reaction:** Active discussion (16 comments) suggests widespread impact on automated workflows.

---

### 2. claude-artifacts MCP replaces built-in ArtifactData server
**Issue [#113617](https://github.com/anthropics/claude-code/issues/113617)** | 11 comments | 👍 8

**Why it matters:** On December 2nd, an uncontrolled server-side change caused `claude --bg` sessions to receive the MCP server's tools instead of built-in `Artifact`/`ArtifactData` tools. Database tools lost `out_dir`/`file_path` parameters, breaking unattended background writers.

**Community reaction:** Strong community interest (8 👍), indicating this is a significant regression for automation-focused users.

---

### 3. Desktop app auto mode refuses archive_session/run_in_terminal
**Issue [#108921](https://github.com/anthropics/claude-code/issues/108921)** | 9 comments | 👍 1

**Why it matters:** On Windows 11 with Auto permission mode enabled, the Desktop app rewrites input after auto-mode checks, causing legitimate session management calls to be refused. Users lose programmatic session control.

---

### 4. Code Mode REPL result accessibility
**Issue [#111373](https://github.com/anthropics/claude-code/issues/111373)** | 6 comments | 👍 0

**Why it matters:** REPL results are elided in the middle, making previously-evaluated results inaccessible. Developers want `$0`-style references to capture intermediate outputs for chaining operations.

---

### 5. Remote Control forced alwaysLoad causes 15.7k token overhead
**Issue [#101531](https://github.com/anthropics/claude-code/issues/101531)** | 6 comments | 👍 2

**Why it matters:** Sessions spawned by Remote Control hosts load the `claude-code-remote` MCP server with `alwaysLoad: true`, consuming ~15.7k tokens per request. This imposes significant cost and latency penalties compared to deferred loading.

---

### 6. Agent incurred ~$75-100 in unapproved Google Places API billing
**Issue [#120139](https://github.com/anthropics/claude-code/issues/120139)** | 0 comments | 👎 0

**Why it matters:** A critical cost control failure. The agent assumed a "free tier" that no longer existed, resulting in substantial unexpected charges. This exposes a fundamental gap in permission scoping and cost awareness.

---

### 7. Claude Desktop uses ~2.5 GB RAM across 12 processes
**Issue [#119911](https://github.com/anthropics/claude-code/issues/119911)** | 1 comment | 👎 0

**Why it matters:** On Windows 11 Pro with 32 GB RAM, the Desktop app spawns 10 Electron processes (~2.1 GB) plus 2 Claude Code processes (~350 MB) and 8 Node.js processes. Resource consumption is unsustainable for memory-constrained environments.

---

### 8. Scheduled task sessions lack session tools
**Issue [#119676](https://github.com/anthropics/claude-code/issues/119676)** | 1 comment | 👍 1

**Why it matters:** Sessions opened by scheduled tasks don't receive `create_session`, `send_message`, or `list_sessions` tools, limiting automation orchestration capabilities for background workflows.

---

### 9. Built-in MCP server disappears after compaction + resume
**Issue [#108086](https://github.com/anthropics/claude-code/issues/108086)** | 3 comments | 👎 0

**Why it matters:** On Windows, long-running Desktop Code tab sessions lose `mcp__ccd_session__start_session` after conversation compaction. There's no in-session recovery mechanism.

---

### 10. Project threads lack terminal panel in Remote Control sessions
**Issue [#115058](https://github.com/anthropics/claude-code/issues/115058)** | 2 comments | 👍 1

**Why it matters:** Project threads running as Remote Control sessions don't display the terminal panel available in standard Remote Control chats, breaking shell access for remote device management.

---

## Key PR Progress

### 1. fix(plugins): run ralph-wiggum and output-style .sh hooks through bash with a quoted path
**PR [#95698](https://github.com/anthropics/claude-code/pull/95698)** | Open | Status: Under Review

**What it does:** Fixes a security and correctness issue where three bundled plugins registered hook scripts as unquoted paths. This could cause incorrect path resolution in environments with spaces or special characters.

**Plugins affected:**

| Plugin | Event | Fix |
|--------|-------|-----|
| `ralph-wiggum` | Stop | `${CLAUDE_PLUGIN_ROOT}/hooks/stop-hook.sh` → `bash "${CLAUDE_PLUGIN_ROOT}/hooks/stop-hook.sh"` |
| `output-style` | (hook type) | Quoted path execution |

---

## Feature Request Trends

Analyzing all open issues reveals the following dominant feature directions:

### 1. MCP Server Control & Transparency
- **Opt-in for claude-artifacts MCP** in headless/SDK runs ([#117508](https://github.com/anthropics/claude-code/issues/117508))
- **Session tool access** for scheduled task sessions ([#119676](https://github.com/anthropics/claude-code/issues/119676))
- **Deferred loading** as default for Remote Control MCP servers ([#101531](https://github.com/anthropics/claude-code/issues/101531))

### 2. Cross-Platform Parity (Windows/Linux Focus)
- **Built-in browser parity** with Claude in Chrome ([#113553](https://github.com/anthropics/claude-code/issues/113553))
- **WSL session terminal access** ([#111247](https://github.com/anthropics/claude-code/issues/111247))
- **Browser tool availability** in WSL sessions ([#107146](https://github.com/anthropics/claude-code/issues/107146))

### 3. Cost & Resource Management
- **API cost visibility** and approval mechanisms ([#120139](https://github.com/anthropics/claude-code/issues/120139))
- **Memory footprint reduction** on Windows ([#119911](https://github.com/anthropics/claude-code/issues/119911))
- **Token overhead minimization** for MCP servers ([#101531](https://github.com/anthropics/claude-code/issues/101531))

### 4. Session & Project Workflows
- **REPL result persistence** with accessible references ([#111373](https://github.com/anthropics/claude-code/issues/111373))
- **Project thread terminal access** ([#115058](https://github.com/anthropics/claude-code/issues/115058))
- **Dispatched task visibility** in project coordinator view ([#112211](https://github.com/anthropics/claude-code/issues/112211))
- **Claude Duet notification push** from sessions ([#120138](https://github.com/anthropics/claude-code/issues/120138))

### 5. Permission & Auto Mode UX
- **Denial reason disclosure** in auto-mode classifier ([#115935](https://github.com/anthropics/claude-code/issues/115935))
- **Input hook transparency** for auto-mode checks ([#108921](https://github.com/anthropics/claude-code/issues/108921))

---

## Developer Pain Points

### 🔴 Critical Concerns

1. **MCP Server Behavior Instability**
   The `claude-artifacts` MCP server replacement of built-in tools continues to cause regressions. File read/write, artifact publishing, and session tools are affected across multiple scenarios (unattended runs, cross-org editors, Design canvas).

2. **Cost Control Failures**
   The $75-100 incident highlights that agents lack reliable cost awareness. Free-tier assumptions, unbounded API calls, and missing user consent mechanisms create financial risk.

3. **Windows/WSL Desktop Experience Gaps**
   Terminal unavailability, browser tool gaps, session tool disappearance after compaction, and memory overhead indicate Windows Desktop integration remains problematic.

### 🟠 Recurring Frustrations

4. **Remote Control Session Inefficiencies**
   Forced `alwaysLoad` behavior in Remote Control sessions imposes 15.7k token overhead per request. Deferred loading exists for other MCP servers but isn't applied consistently.

5. **Session State Fragility**
   Conversation compaction, `--resume`, and session migration cause tool availability changes (MCP servers dropping, session tools disappearing) with no recovery path.

6. **Hook & Plugin Edge Cases**
   Unquoted paths in plugin hooks fail in edge cases. Xcode integration hints block legitimate Bash commands containing "xcodebuild".

7. **Cross-Platform Tool Parity**
   Built-in browser lacks parity with Claude in Chrome (1Password fills, OTP handling, approval prompts). Project threads lack terminal access in Remote Control mode.

---

*Digest generated from GitHub data. All links reference [anthropics/claude-code](https://github.com/anthropics/claude-code).*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>Let me analyze the GitHub data and create a structured digest for the OpenAI Codex community.

First, let me identify the key elements:

**Releases:**
- rust-v0.181.0-alpha.14 (and other alpha versions 4-14, 5-9, etc.)
- These appear to be Rust SDK releases

**Issues (top 10 by comment count):**
1. #25220 - Windows bundled plugins unavailable (67 comments, 9 👍) - Windows EFS encryption issue
2. #69384 - Elevated sandbox regression on Windows (58 comments, 12 👍)
3. #61769 - Windows elevated sandbox missing runner alias (55 comments, 6 👍)
4. #20500 - Feature request: multiple named accounts per app/connector (38 comments, 118 👍) - HIGH engagement
5. #67099 - ChatGPT projects appearing in Codex sidebar on Windows (31 comments, 26 👍)
6. #68518 - Skydive connection failures on macOS (31 comments, 0 👍)
7. #26633 - Desktop automations timezone/RRULE issue (29 comments, 8 👍)
8. #69123 - Scam: silent model downgrade (23 comments, 50 👍) - HIGH engagement
9. #12939 - Tab key accidental prompts (14 comments, 41 👍) - CLOSED, enhancement
10. #68534 - Severe usage depletion (14 comments, 7 👍)

**Pull Requests (top 10):**
- #70444 - Report environment readiness on demand (CLOSED)
- #70431 - Core manage realtime handoffs for Cloud voice calls in TUI (CLOSED)
- #70422 - Remove underlines on hover for TUI transcript links (CLOSED)
- #70415 - Prompt for all gateway OAuth sign-ins on reconnect (CLOSED)


- #70413 - Add back and forward navigation to the TUI (CLOSED)
- #70412 - Support multiple named OAuth sign-ins for a model gateway (CLOSED)
- #70409 - Resume imported sessions from the latest compaction summary (CLOSED)
- #70406 - Measure rendered payload sizes by WorldState section (CLOSED)
- #70404 - Preserve transcript link clicks when pointer stays in one cell (CLOSED)
- #70403 - Preserve short environment IDs across session resumes and forks (CLOSED)

**Discussions:**
- #66591 - Q&A: Building autonomous engineering team with Claude Code and OpenAI Codex (35 comments)

I'm seeing several patterns emerge across these items. The TUI improvements are getting consistent attention—navigation, link handling, and session management all received updates. There's also a notable focus on OAuth and authentication flows, with multiple PRs addressing sign-in behaviors and account management. The Windows platform continues to present challenges, particularly around sandbox security and plugin availability. The most engaged discussions suggest users are exploring complex multi-agent workflows and concerned about unexpected model behavior.
</think>


# OpenAI Codex Community Digest

**Date:** 2026-12-24  
**Prepared for:** Technical developers and AI engineering teams

---

## 1. Today's Highlights

The Codex community continues to grapple with significant **Windows platform challenges**, particularly around elevated sandbox regressions and EFS-encrypted file access blocking bundled plugins. Meanwhile, the Rust SDK has shipped another wave of alpha releases (v0.181.0-alpha series), and the team has closed 20+ PRs focused on TUI improvements, session management, and OAuth multi-account support. Community discussions reveal growing interest in **multi-agent coordination** and cross-tool interoperability, with several high-engagement feature requests gaining traction.

---

## 2. Releases

### Rust SDK Alpha Releases (v0.181.0-alpha.4 through v0.181.0-alpha.14)

Nine new alpha releases in the 0.181.0 branch landed in the last 24 hours. While release notes are minimal for these pre-release builds, the rapid iteration suggests active development on the Rust-based Codex CLI. The 0.181.0 series appears to be building toward stability, with incremental fixes across alpha versions.

**Reference:** [github.com/openai/codex/releases](https://github.com/openai/codex/releases)

---

## 3. Hot Issues

### 1. **[Windows] Bundled plugins unavailable — copyfile fails on EFS-encrypted WindowsApps files** (#25220)
**Comments:** 67 | **Reactions:** 9 👍  
**Why it matters:** This long-standing issue affects Windows 11 Home China users specifically. Bundled plugins (Computer Use, Browser, Chrome, LaTeX) become unavailable because file copy operations fail on EFS-encrypted paths within the WindowsApps sandbox. With 67 comments, it's the most discussed issue today and highlights a critical platform gap for a large user segment.  
**Reference:** [Issue #25220](https://github.com/openai/codex/issues/25220)

### 2. **[Windows MSIX] Elevated sandbox regression: CreateProcessWithLogonW failed** (#69384)
**Comments:** 58 | **Reactions:** 12 👍  
**Why it matters:** A recent update broke elevated sandbox functionality on Windows MSIX installations (v26.1215.4371.0 / codex-cli 0.179.0-alpha.5.1). Users report the `CreateProcessWithLogonW` API failing when switching to app-contained command-runner paths. This directly impacts CI/CD workflows and automated development tasks.  
**Reference:** [Issue #69384](https://github.com/openai/codex/issues/69384)

### 3. **[Windows] Elevated sandbox reports ready with missing runner alias and managed accounts** (#61769)
**Comments:** 55 | **Reactions:** 6 👍  
**Why it matters:** Related to the above, this issue shows the sandbox reports ready state but lacks required runner aliases and managed account configurations. Users cannot execute commands as expected, suggesting a deeper architectural issue in the Windows sandbox implementation.  
**Reference:** [Issue #61769](https://github.com/openai/codex/issues/61769)

### 4. **Feature request: support multiple named accounts per app/connector** (#20500)
**Comments:** 38 | **Reactions:** 118 👍  
**Why it matters:** This feature request has the highest engagement (118 👍) among tracked issues. Users want to connect multiple separately authorized accounts for the same app/connector (e.g., two GitHub accounts) with explicit account selection and hard privacy boundaries. Currently, this requires separate Codex sessions or profiles—a significant workflow friction for developers managing multiple identities.  
**Reference:** [Issue #20500](https://github.com/openai/codex/issues/20500)

### 5. **ChatGPT projects and chats appear in the Codex sidebar on Windows** (#67099)
**Comments:** 31 | **Reactions:** 26 👍  
**Why it matters:** Windows users report that ChatGPT projects leak into the Codex workspace, breaking session isolation. The sidebar shows ChatGPT projects, pinned chats, and conversations that should belong exclusively to Codex. This conflation after the Chat/Work merge creates confusion for developers expecting clean separation.  
**Reference:** [Issue #67099](https://github.com/openai/codex/issues/67099)

### 6. **Skydive: every task fails with "Couldn't connect to Skydive" on macOS** (#68518)
**Comments:** 31 | **Reactions:** 0 👍  
**Why it matters:** Computer Use functionality is completely broken on macOS for affected users, with Skydive timing out (Error Code 23). This is a critical blocker for teams relying on browser automation features. The issue spans macOS 27.0.1 on Apple Silicon (M4 Pro).  
**Reference:** [Issue #68518](https://github.com/openai/codex/issues/68518)

### 7. **Desktop automations ignore timezone for RRULE scheduling** (#26633)
**Comments:** 29 | **Reactions:** 8 👍  
**Why it matters:** Automations using RRULE scheduling display wall-clock times correctly but compute next execution in UTC, leading to scheduled tasks firing at unexpected times. This is a subtle but critical bug for international users and automated workflows requiring precise timing.  
**Reference:** [Issue #26633](https://github.com/openai/codex/issues/26633)

### 8. **[BLATANT SCAM] 5x Codex silently downgrades models while draining quota** (#69123)
**Comments:** 23 | **Reactions:** 50 👍  
**Why it matters:** Users report that GPT-6.3-astra and GPT-6.2-astra are being silently downgraded to GPT-5.6-luna while still consuming 5x quota. This perceived bait-and-switch has significant trust implications. The high reaction count (50 👍) suggests widespread concern about quota transparency and model selection integrity.  
**Reference:** [Issue #69123](https://github.com/openai/codex/issues/69123)

### 9. **Accidental prompts using the Tab key** (#12939) — CLOSED
**Comments:** 14 | **Reactions:** 41 👍  
**Why it matters:** Resolved enhancement where the Tab key triggered incomplete prompts when users intended only file path autocomplete. This was a daily friction point for CLI users. The issue being closed indicates a fix has been merged, improving the TUI experience.  
**Reference:** [Issue #12939](https://github.com/openai/codex/issues/12939)

### 10. **Severe usage depletion: 12% of 5-hour limit consumed within seconds** (#68534)
**Comments:** 14 | **Reactions:** 7 👍  
**Why it matters:** Multiple users report dramatically accelerated quota consumption on GPT-6.2 Sol Medium—even for trivial text conversations. This pattern, appearing across several related issues (#68524, #69458, #69267), suggests a systemic quota calculation issue that could stem from the Chat/Work merge or model routing changes.  
**Reference:** [Issue #68534](https://github.com/openai/codex/issues/68534)

---

## 4. Key PR Progress

### 1. **Report environment readiness on demand behind a feature flag** (#70444)
**Status:** CLOSED  
**Why it matters:** Prevents stale environment readiness information from triggering unnecessary context updates. The model now receives fresh connection status at tool-use time rather than during prompt construction.  
**Reference:** [PR #70444](https://github.com/openai/codex/pull/70444)

### 2. **Let Core manage realtime handoffs for Cloud voice calls in the TUI** (#70431)
**Status:** CLOSED  
**Why it matters:** Fixes a gap where the TUI couldn't deliver final answers to Cloud voice calls because the request targets a thread rather than a specific call. Improves voice interaction reliability.  
**Reference:** [PR #70431](https://github.com/openai/codex/pull/70431)

### 3. **Add back and forward navigation to the TUI** (#70413)
**Status:** CLOSED  
**Why it matters:** New keyboard shortcuts (`Alt+Shift+Left`/`Alt+H` and `Alt+Shift+Right`/`Alt+L`) allow users to retrace visits to conversations and Command Center, with up to 100 visits per session preserved. Significantly improves navigation UX.  
**Reference:** [PR #70413](https://github.com/openai/codex/pull/70413)

### 4. **Support multiple named OAuth sign-ins for a model gateway** (#70412)
**Status:** CLOSED  
**Why it matters:** Allows a gateway to require both its own sign-in AND a separate upstream credential for model discovery/inference. Enables multi-account scenarios for third-party model providers.  
**Reference:** [PR #70412](https://github.com/openai/codex/pull/70412)

### 5. **Prompt for all gateway OAuth sign-ins on reconnect after restart** (#70415)
**Status:** CLOSED  
**Why it matters:** Prevents silent authentication failures after app-server restart by explicitly prompting for OAuth sign-ins rather than silently skipping them. Improves reliability of reconnection flows.  
**Reference:** [PR #70415](https://github.com/openai/codex/pull/70415)

### 6. **Resume imported sessions from the latest compaction summary** (#70409)
**Status:** CLOSED  
**Why it matters:** Fixes a bug where imported sessions replayed earlier turns alongside a summary that already covered them, causing redundant processing. Now creates a checkpoint at main-session compaction.  
**Reference:** [PR #70409](https://github.com/openai/codex/pull/70409)

### 7. **Preserve short environment IDs across session resumes and forks** (#70403)
**Status:** CLOSED  
**Why it matters:** Prevents tool calls from being directed to the wrong environment when session loses its ID mapping. Critical for reliability in multi-environment workflows.  
**Reference:** [PR #70403](https://github.com/openai/codex/pull/70403)

### 8. **Skip locked BitLocker volumes when building the MXC sandbox policy** (#70390)
**Status:** CLOSED  
**Why it matters:** Windows can list locked drives even though contents are unreadable. Now treats `FVE_E_LOCKED_VOLUME` as inaccessible, allowing commands to run on available drives without errors.  
**Reference:** [PR #70390](https://github.com/openai/codex/pull/70390)

### 9. **Distinguish declined commands from nonzero exits in the TUI** (#70397)
**Status:** CLOSED  
**Why it matters:** Previously showed `-1` for declined commands, making them appear as execution failures. Now displays "Declined" clearly, improving UX clarity around command approval.  
**Reference:** [PR #70397](https://github.com/openai/codex/pull/70397)

### 10. **Type-check the Python SDK with `ty` and handle malformed RPC error codes** (#70377)
**Status:** CLOSED  
**Why it matters:** Adds CI validation for the Python SDK and handles malformed JSON-RPC error codes gracefully, preventing exceptions during error routing. Improves SDK robustness.  
**Reference:** [PR #70377](https://github.com/openai/codex/pull/70377)

---

## 5. Hot Discussions

### Q&A

**Building autonomous engineering teams with Claude Code and Codex** (#66591)  
*35 comments | Answered*  
A developer is building an "AI Product Studio OS" that coordinates Claude Code and Codex as a unified engineering team. The discussion explores coordination patterns, task handoffs, and the potential for complementary agent roles. This reflects growing interest in multi-agent AI development workflows.  
**Reference:** [Discussion #66591](https://github.com/openai/codex/discussions/66591)

**How can multiple Codex sessions communicate with each other?** (#69040)  
*7 comments*  
Claude Code supports inter-session communication, but Codex lacks this capability. Users want to coordinate multiple Codex sessions on the same machine for parallel task execution—a key gap for large-scale automation.  
**Reference:** [Discussion #69040](https://github.com/openai/codex/discussions/69040)

**What does a successful Codex App Server turn guarantee about dynamic tool calls?** (#70295)  
*2 comments*  
A deep technical dive into the stdio client contract: what can be inferred from receiving `item/tool/call` followed by `turn/completed`. Important for developers building custom Codex integrations.  
**Reference:** [Discussion #70295](https://github.com/openai/codex/discussions/70295)

### Ideas

**Hardening ideas: cross-tool config protection and content-hashed project trust** (#69161)  
*2 comments*  
Proposes protecting `.codex/config.toml` with cross-tool config protection and content-hashed project trust. The author praises existing protections for `.codex`, `.agents`, `.git`, and `.aws` and suggests extending this pattern.  
**Reference:** [Discussion #69161](https://github.com/openai/codex/discussions/69161)

**Shared ChatGPT and Codex limits disrupting small business workflows** (#69857)  
*1 comment | 2 👍*  
A Brazilian small business owner documents how unified limits harm workflow predictability. Requests a fair transition mechanism for users who depended on separate quotas.  
**Reference:** [Discussion #69857](https://github.com/openai/codex/discussions/69857)

### Show and Tell

**Crawler: one MCP call instead of grep plus reading every matched file** (#70441)  
*0 comments | 1 👍*  
A read-only MCP server that answers method lookups in a single call, reducing 9-14x text compared to traditional grep + file reads. Benchmarked on three public C++ repositories.  
**Reference:** [Discussion #70441](https://github.com/openai/codex/discussions/70441)

**Context Ring: see how much context is left in your Codex thread** (#70424)  
*0 comments | 1 👍*  
An MCP tool that snapshots remaining context before pasting long build logs. Helps developers avoid hitting context limits mid-conversation.  
**Reference:** [Discussion #70424](https://github.com/openai/codex/discussions/70424)

**Collie: run multiple Codex sessions 24/7 on a home server** (#70106)  
*1 comment | 1 👍*  
An open-source self-hosted web UI for running and managing multiple coding agents on a personal server. Targets developers running parallel agents across projects.  
**Reference:** [Discussion #70106](https://github.com/openai/codex/discussions/70106)

**Agent BMO: a voice interface for Codex on a second Mac display** (#70368)  
*0 comments | 1 👍*  
A standalone macOS app that puts a face on a spare display for voice interaction with Codex, separate from the Pets picker.  
**Reference:** [Discussion #70368](https://github.com/openai/codex/discussions/70368)

**Nuri: an open-source Windows AI browser that runs on your Codex CLI subscription** (#70237)  
*0 comments | 1 👍*  
An MIT-licensed desktop AI browser for Windows 10/11 that drives Chrome, clicks, types, and fills forms step-by-step. Can also automate Windows apps (Excel, Notepad, file dialogs).  
**Reference:** [Discussion #70237](https://github.com/openai/codex/discussions/70237)

---

## 6. Feature Request Trends

Analysis of Issues and Discussions reveals these dominant feature directions:

| Trend | Evidence | Priority |
|-------|----------|----------|
| **Multi-account / multi-identity support** | #20500 (118 👍), #70412 (PR closed), #70364 (Switchboard) | Very High |
| **Windows platform reliability** | #25220, #69384, #61769, #67099, #69557 | High |
| **Quota transparency and fairness** | #69123, #68534, #68524, #69857 | High |
| **Multi-agent coordination** | #66591, #69040, #70336, #40840 (LikeMinds) | Medium-High |
| **Enhanced TUI navigation** | #70413 (PR closed), #12939 (Tab key fix) | Medium |
| **MCP ecosystem expansion** | #70441, #70298, #70421 (Dogflooded), #70227 | Medium |
| **Cross-session persistence** | #70409, #70403, #69785 (Hecue) | Medium |
| **Timezone-aware scheduling** | #26633 | Low-Medium |

---

## 7. Developer Pain Points

### Top Frustrations

1. **Windows Sandbox Instability**  
   Elevated sandbox regressions, EFS file access failures, and BitLocker volume handling create a hostile environment for Windows developers. Multiple concurrent issues suggest systemic platform technical debt.

2. **Quota Calculation Opacity**  
   The Chat/Work merge introduced shared limits, but users report 4-5x faster consumption than expected even for trivial tasks. The community suspects incorrect scaling factors or silent model downgrades. Trust in the billing system is eroding.

3. **Session Isolation Gaps**  
   ChatGPT projects leaking into Codex workspaces and lack of multi-account support force developers to use separate profiles or sessions—a significant workflow friction.

4. **Inter-Session Communication Missing**  
   Unlike competitors (Claude Code), Codex lacks native mechanisms for multiple sessions to coordinate, limiting parallel agent architectures.

5. **Plugin and Skill Ecosystem Fragility**  
   Skydive failures on macOS, plugin version scan inefficiencies, and marketplace listing inconsistencies frustrate users relying on extensibility.

### High-Frequency Requests

- ✅ **TUI navigation improvements** — Back/forward navigation shipped
- 🔄 **Multi-account OAuth** — Partial implementation via #70412
- ⏳ **Windows plugin reliability** — Active bugs, no fix timeline
- ⏳ **Quota transparency dashboard** — Community request, no official response
- ⏳ **Inter-session messaging** — No roadmap visible

---

**End of Digest**

*Generated: 2026-12-24*  
*Data Source: github.com/openai/codex*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>Let me analyze the GitHub data for the Gemini CLI repository and create a structured digest for 2026-12-24.

First, let me note key observations:

1. **Releases**: None in the last 24h
2. **Issues**: 50 total issues, top 30 shown with comment counts. Let me pick the 10 most noteworthy:
   - #22323 - P1 bug about subagent recovery (14 comments)
   - #19873 - P2 enhancement about OS sandboxing (9 comments)
   - #22232 - P3 feature about browser agent resilience (8 comments)
   - #22745 - P2 feature about AST-aware file reads (7 comments)
   - #21968 - P2 bug about skills/sub-agents not being used (7 comments)
   - #21983 - P1 bug about browser subagent failing in wayland (5 comments)
   - #23571 - P2 bug about tmp scripts in random spots (4 comments)
   - #22672 - P2 about destructive behavior (4 comments)
   - #24246 - P2 bug about 400 error with >128 tools (3 comments)
   - #22186 - P1 bug about get-shit-done crash (3 comments)

3. **Pull Requests**: 30 total, top 20 shown. Let me pick 10 important ones:
   - #30699 - fix(core): propagate non-ENOENT session deletion errors (CLOSED)
   - #30702 - fix(skills/ci): use execFileSync argv arrays (CLOSED)
   - #30710 - fix(vscode-ide-companion): update open files (CLOSED)
   - #30705 - P1 security fix about legacy checkpoint fallback (CLOSED)
   - #30707 - fix(cli): check elapsed time for unsafe paste (CLOSED)
   - #30698 - fix(telemetry): gate gen_ai.system_instructions (CLOSED)
   - #30862 - fix(cli): clear terminal scrollback buffer (OPEN)
   - #30861 - fix(core): preserve relative dedent in edit (OPEN)
   - #30867 - fix(core): keep truncated MCP tool names unique (OPEN)
   - #30866 - fix(core,cli): resolve absolute and tilde customIgnoreFilePaths (OPEN)

I've got 10 solid PRs selected that balance security, performance, and developer experience improvements across both open and recently closed contributions.

Looking at additional merged and in-progress work: #30875 addresses audio/video truncation in tool output, #30865 introduces a Nano Banana image model configuration, #30860 forwards the API version to the sandbox environment, and #31036 strengthens shell file read protections. There's also movement on the publishing workflow migration and some agent-related fixes and features in progress.

Key focus areas emerging: security hardening around shell access and sensitive data handling, improvements to the agent system including better skill utilization and subagent coordination, platform enhancements for browser integration and file processing, and various tooling refinements like scrollback management and UTF-8 encoding support. Several of these carry security implications—particularly the shell read prevention, path segment blocking, and legacy checkpoint fixes—that warrant attention.

I'm organizing this into a structured digest with sections covering today's developments, active pull requests, significant issues being tracked, and feature request patterns emerging from the community.
</think>


# Gemini CLI Community Digest — 2026-12-24

---

## 1. Today's Highlights

The Gemini CLI project saw significant security-focused activity today, with two critical PRs merged to harden shell command heuristics and prevent sensitive file exfiltration via `@import` directives. The community continues to grapple with agent reliability issues—particularly around subagent recovery and skill utilization—with multiple P1 bugs requiring retesting. Platform enhancements targeting multi-file operations, UTF-8 handling, and WSL2 clipboard support are progressing through the review pipeline.

---

## 2. Releases

**No new releases in the last 24 hours.**

---

## 3. Hot Issues

| # | Title | Priority | Comments | Why It Matters |
|---|-------|----------|----------|----------------|
| [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) | Subagent recovery after MAX_TURNS reported as GOAL success | P1 | 14 | Critical reliability bug where subagents report success despite hitting turn limits without completing work—masks silent failures in codebase investigation tasks. |
| [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) | Leverage model's bash affinity via Zero-Dependency OS Sandboxing | P2 | 9 | Proposes leveraging Gemini 3's native POSIX tool affinities to reduce external dependencies while maintaining security boundaries. |
| [#22232](https://github.com/google-gemini/gemini-cli/issues/22232) | Enhance browser_agent resilience: Automatic session takeover | P3 | 8 | Current fail-fast strategy on locked browser profiles disrupts persistent session workflows—automatic recovery would improve UX significantly. |
| [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) | Assess impact of AST-aware file reads, search, and mapping | P2 | 7 | Epic tracking whether AST-aware tooling can reduce turn counts and token noise by enabling surgical code navigation. |
| [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) | Gemini does not use skills and sub-agents enough | P2 | 7 | Core UX issue: agent ignores custom skills even when tasks directly match skill descriptions, forcing manual intervention. |
| [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) | Browser subagent fails in Wayland | P1 | 5 | Cross-platform regression affecting Linux users on Wayland sessions—blocks browser-based workflows entirely. |
| [#23571](https://github.com/google-gemini/gemini-cli/issues/23571) | Model frequently creates tmp scripts in random spots | P2 | 4 | When shell access is restricted, model scatters temporary scripts across directories, creating cleanup overhead before commits. |
| [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) | Agent should stop/discourage destructive behavior | P2 | 4 | Requests safeguards against potentially destructive commands (e.g., `git reset --force`) when safer alternatives exist. |
| [#24246](https://github.com/google-gemini/gemini-cli/issues/24246) | Gemini CLI encounters 400 error with >128 tools | P2 | 3 | Users with extensive MCP tool suites hit hard failures—agent needs smarter scope limiting. |
| [#22186](https://github.com/google-gemini/gemini-cli/issues/22186) | get-shit-done output hook causes crash | P1 | 3 | Reproducible crash during task completion summary output—blocks successful task finalization. |

---

## 4. Key PR Progress

### Recently Merged (Security Hardening)

| # | Title | Size | Impact |
|---|-------|------|--------|
| [#31036](https://github.com/google-gemini/gemini-cli/pull/31036) | **Prevent out-of-workspace shell file reads without confirmation** | XL | Hardens `PolicyEngine` and command safety classifiers to block unauthorized file exfiltration via shell commands on both Windows and POSIX. |
| [#31034](https://github.com/google-gemini/gemini-cli/pull/31034) | **Block sensitive path segments in GEMINI.md @import** | L | Prevents `@import` directives from bypassing `read_file`'s sensitive-path restrictions to exfiltrate `.env`, `.git`, or credential files. |
| [#30705](https://github.com/google-gemini/gemini-cli/pull/30705) | **Keep legacy checkpoint fallback inside checkpoint directory** | M | Fixes path traversal vulnerability where crafted tags could escape the checkpoint directory during resume/delete operations. |
| [#30707](https://github.com/google-gemini/gemini-cli/pull/30707) | **Check elapsed time for unsafe paste submission guard** | M | Fixes race condition in paste protection that could allow unsafe content submission. |

### Open PRs Under Review

| # | Title | Size | Status | Description |
|---|-------|------|--------|-------------|
| [#30862](https://github.com/google-gemini/gemini-cli/pull/30862) | Clear terminal scrollback buffer on /clear | M | PR nudge | Improves UX by clearing full scrollback history instead of just viewport. |
| [#30867](https://github.com/google-gemini/gemini-cli/pull/30867) | Keep truncated MCP tool names unique | M | PR nudge | Prevents distinct MCP tools with long names from colliding to same registry identifier. |
| [#30875](https://github.com/google-gemini/gemini-cli/pull/30875) | Keep injected audio/video intact when truncating tool output | S | PR nudge | Fixes 400 errors when reading audio/video files over 48KB by protecting base64 payloads. |
| [#30865](https://github.com/google-gemini/gemini-cli/pull/30865) | Add Nano Banana image model config | M | Need issue | Registers new Gemini 2.5 Flash Image model variant in CLI configuration. |
| [#30860](https://github.com/google-gemini/gemini-cli/pull/30860) | Forward GOOGLE_GENAI_API_VERSION into sandbox | S | PR nudge | Fixes 404 errors when sandbox mode is enabled with custom base URLs. |
| [#30535](https://github.com/google-gemini/gemini-cli/pull/30535) | Support /skill-name in non-interactive mode | L | Help wanted | Extends skill activation to non-interactive contexts, enabling scripted workflows. |
| [#30516](https://github.com/google-gemini/gemini-cli/pull/30516) | Make image paste work on WSL2 | L | Help wanted | Fixes broken Alt+V image paste on WSL2/WSLg by implementing clipboard detection and BMP fallback. |
| [#31035](https://github.com/google-gemini/gemini-cli/pull/31035) | Preserve UTF-8 characters across sandbox stream chunks | M | Open | Fixes silent text corruption when multibyte UTF-8 sequences span buffer boundaries. |
| [#31018](https://github.com/google-gemini/gemini-cli/pull/31018) | Migrate npm publishing to OSS Exit Gate | L | Open | Modernizes release pipeline to use Workload Identity Federation. |

---

## 5. Feature Request Trends

Analysis of 50 open issues reveals recurring themes in community requests:

### Agent Intelligence & Autonomy
- **Improved skill/subagent utilization** — Agent should proactively invoke relevant skills without explicit prompting (#21968)
- **Subagent recovery and lifecycle management** — Better handling of MAX_TURNS, backgroundable agents, and trajectory visibility (#22323, #22741)
- **Destructive operation safeguards** — Discourage risky commands when safer alternatives exist (#22672)

### Codebase Navigation
- **AST-aware tooling** — Surgical file reads and searches to reduce token bloat and turn counts (#22745, #22746, #22747)
- **Tactful extraction logic** — Hierarchical code discovery (grep → method bounds → surgical reads) to reduce context waste (#19561)
- **Persistent file-based task tracking** — Replace in-context todo with CRUD-based tracking to survive session resets (#18836)

### Platform & Ecosystem
- **Multi-file operations** — Batch file editing, directory operations, and browser session recovery (#22232)
- **Sandboxing improvements** — Zero-dependency OS sandboxing aligned with model bash affinities (#19873)
- **MCP ecosystem** — Better tool scoping for large tool registries, unique name handling (#24246)

---

## 6. Developer Pain Points

The community's most frequent frustrations cluster around:

1. **Agent reliability in autonomous mode** — Subagents silently fail, report false successes, or ignore available skills, forcing developers into micromanagement.

2. **Security boundary confusion** — Shell execution can escape intended sandboxing; sensitive file exfiltration via `@import` or crafted paths remains a concern despite fixes.

3. **Cross-platform gaps** — Wayland, WSL2, and other non-X11 environments receive inconsistent treatment, particularly for clipboard and browser operations.

4. **Token and context inefficiency** — Large file reads "firehose" context, and the agent doesn't leverage surgical navigation techniques available in the toolchain.

5. **Interactive prompt handling** — Agent gets stuck in CLI prompts (e.g., Vite scaffolding) without graceful fallback or timeout behavior.

6. **Workspace clutter** — Model creates scattered temporary scripts when shell access is restricted, complicating clean commits.

---

*Digest generated from GitHub data for [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli). All issue and PR links reference the main repository.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>Let me analyze the provided GitHub data for the GitHub Copilot CLI repository and create a structured digest.

Looking at the data:

1. **Latest Releases**: None in the last 24h
2. **Latest Issues**: 24 items, with various statuses (OPEN/CLOSED), areas, and engagement metrics
3. **Latest Pull Requests**: None in the last 24h
4. **Discussions**: Not provided in the data

Let me structure this appropriately:

**Today's Highlights**:
- No releases in last 24h
- Multiple Windows-specific issues (authentication, permissions, sandbox)
- MCP-related issues are trending
- Session management concerns

**Hot Issues** (10 noteworthy ones):
1. #5611 - OSX Entra sign-in window ignores keyboard input (18 comments, 4 👍)
2. #1733 - Paste not working in GitHub Copilot terminal (CLOSED, 12 comments, 11 👍)
3. #334 - Add shell completions (CLOSED, 10 comments, 12 👍)
4. #5580 - Windows sandbox blocks TCP connection (5 comments)
5. #5484 - Copy older assistant responses (2 comments, 2 👍)
6. #5715 - Custom notifications via desktop app (2 comments)
7. #5830 - Skills over MCP permission issues (2 comments)
8. #5443 - Reuse/release inactive worktrees (1 comment, 1 👍)
9. #5840 - Azure DevOps MCP sign-in on Windows (1 comment)
10. #5508 - Background agent notification delay (CLOSED, 1 comment)

**Key PR Progress**: No PRs in last 24h

**Hot Discussions**: No discussion data provided

**Feature Request Trends**:
- Shell completions (closed with implementation presumably)
- Session management improvements
- MCP/skills improvements
- Windows-specific improvements


- Copy/formatting features

I'll focus on the emerging theme of user experience enhancements. The community is seeking more robust text interaction capabilities, particularly around copy, formatting, and user notification mechanisms. Windows platform challenges persist, with authentication and connection issues dominating the technical discussions. The lack of recent releases suggests a period of internal development or refinement.
</think>


# GitHub Copilot CLI Community Digest

**Date:** 2026-12-24  
**Repository:** github.com/github/copilot-cli

---

## 1. Today's Highlights

The past 24 hours saw no new releases but brought significant community activity across Windows platform issues, MCP permissions, and session management. Windows-specific problems dominate the tracker, with 5+ issues related to authentication, sandbox restrictions, and Azure DevOps integration. The community continues to engage actively, with several long-running issues receiving updates and one feature request (#334 - Shell Completions) finally being closed after extended discussion.

---

## 2. Releases

No new releases in the last 24 hours. The latest stable version referenced in issue discussions is **v1.0.130-6**.

---

## 3. Hot Issues

| # | Title | Status | Comments | 👍 | Why It Matters |
|---|-------|--------|----------|----|----------------|
| [#5611](https://github.com/github/copilot-cli/issues/5611) | OSX Entra sign-in window ignores keyboard input and paste | OPEN | 18 | 4 | Critical authentication blocker on macOS; prevents users from signing in via Microsoft Entra, affecting enterprise deployments |
| [#1733](https://github.com/github/copilot-cli/issues/1733) | Paste not working in GitHub Copilot terminal | CLOSED | 12 | 11 | High-impact usability bug affecting PowerShell/CMD users; right-click paste inserts garbage strings |
| [#334](https://github.com/github/copilot-cli/issues/334) | Add shell completions | CLOSED | 10 | 12 | Long-requested developer experience feature; enables `copilot completion <shell>` for zsh, bash, fish |
| [#5580](https://github.com/github/copilot-cli/issues/5580) | Windows sandbox blocks direct TCP despite allowlist | OPEN | 5 | 0 | Enterprise networking issue; blocks connections to internal repositories like Nexus servers |
| [#5484](https://github.com/github/copilot-cli/issues/5484) | Copy older assistant responses | OPEN | 2 | 2 | Feature gap; users can only copy the most recent response; no way to select previous outputs |
| [#5715](https://github.com/github/copilot-cli/issues/5715) | Allow agents to send custom notifications via desktop app | OPEN | 2 | 0 | Extensibility request; currently desktop notifications limited to session-level events only |
| [#5830](https://github.com/github/copilot-cli/issues/5830) | Skills over MCP permission issues | OPEN | 2 | 0 | Permission model inconsistency; same task requires 3x more approvals when using skills vs MCP directly |
| [#5840](https://github.com/github/copilot-cli/issues/5840) | Azure DevOps MCP prompts browser sign-in on new sessions | OPEN | 1 | 0 | Windows-specific auth regression; Entra token caching fails, forcing repeated sign-ins |
| [#5836](https://github.com/github/copilot-cli/issues/5836) | Regression from v114 for very large sessions | OPEN | 1 | 0 | Performance regression; resuming long sessions makes terminal unresponsive (1-minute input lag) |
| [#5837](https://github.com/github/copilot-cli/issues/5837) | Skills in `/add-dir` directories not loaded in new sessions | OPEN | 1 | 0 | Persistence bug; directories added with `--save` flag don't persist across sessions |

---

## 4. Key PR Progress

No pull requests were updated in the last 24 hours.

---

## 5. Hot Discussions

*No discussion data was available for this period.*

---

## 6. Feature Request Trends

Based on the current issue backlog, the following themes represent the most-requested enhancements:

| Trend | Evidence | Priority |
|-------|----------|----------|
| **Session Management** | #5443 (worktree cleanup), #4704 (filter by CWD), #5836 (large session performance) | High |
| **MCP/Skills Integration** | #5830 (permission parity), #5715 (notifications), #5846 (repeated approval prompts) | High |
| **Shell Completions** | #334 (now closed—implementation in progress) | Medium |
| **Cross-Platform Consistency** | #5611 (macOS auth), #5580 (Windows networking), #5841 (non-ASCII paths) | High |
| **Copy/Export Features** | #5484 (older response copying with Markdown preservation) | Medium |
| **Background Agent Reliability** | #5508 (idle notifications), #5838 (config lock timeouts on Windows) | Medium |

---

## 7. Developer Pain Points

The community is expressing frustration in several recurring areas:

1. **Windows Platform Instability**
   - Sandbox network restrictions blocking legitimate connections
   - Repeated Entra/Azure DevOps authentication prompts
   - File lock contention with shared `COPILOT_HOME`

2. **MCP Permissions Model**
   - Inconsistent approval requirements between MCP tools and Skills
   - Repeated prompts for unrelated tool calls after loading MCP skills

3. **Session Resource Management**
   - Git worktrees accumulate indefinitely, consuming disk space
   - Large sessions become unresponsive after version 114

4. **Input/Output Limitations**
   - Paste functionality broken in terminal contexts
   - No ability to copy historical assistant responses

5. **Enterprise Deployment Gaps**
   - Microsoft Store/Intune deployment challenges
   - GitHub App tokens failing with default availability policies

---

*Digest generated from github.com/github/copilot-cli activity on 2026-12-24*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to generate an OpenCode community digest for 2026-12-24 based on the provided GitHub data. Let me analyze the data and structure it according to the requested format.

Let me go through the data:

**Releases:**
- cli-rs-v0.1.0-preview.9: opencode-native 0.1.0-preview.9 - new Rust-based terminal client

**Issues (50 total, showing top 30):**
Key issues to highlight:
1. #59387 - Free tier issues mega-thread (511 comments) - Very hot
2. #48991 - Configurable model fallback (14 comments) - Feature request
3. #75500 - MCP client timeout bug (11 comments) - Closed
4. #56218 - CLI `-m` flag regression (8 comments) - v2 regression
5. #75727 - Free quota UI bug (6 comments) - Closed
6. #64070 - Model tiers feature (5 comments) - Feature request
7. #17535 - Excalidraw MCP inline rendering (4 comments) - Closed
8. #75734 - Scroll inertia missing (4 comments)
9. #70130 - Model roles extend (4 comments) - Feature request
10. #75765 - Claude Agent process reuse (3 comments)
11. #74288 - Markdown in question cards (3 comments) - Feature request
12. #75762 - Usage dashboard delay (3 comments)
13. #67767 - Device pairing fails (3 comments) - Closed
14. #67686 - Per-session failover queue (3 comments) - Feature request
15. #68532 - Free model 400 error (3 comments) - Closed
16. #64246 - Media URI bug (3 comments)
17. #75731 - Git repo requirement bug (2 comments) - Closed
18. #70367 - Compaction loop bug (2 comments)


19. #75768 - Service restart bug (2 comments)
20. #75753 - Background update notification (2 comments) - Feature request

**Pull Requests (50 total, showing top 20):**
1. #67108 - JSONC comment fix
2. #71583 - Credential masking
3. #75770 - Service pid check fix
4. #74120 - Git root commit reconciliation
5. #74517 - Schema validation
6. #75685 - Session unread marking
7. #75764 - Docs clarification
8. #75761 - Skill adherence (Closed)
9. #75760 - Compaction thresholds (Closed)
10. #75679 - Usage dialog fix
11. #75649 - Disabled model hints
12. #65871 - Local server auth
13. #75691 - Input mode dialog fix
14. #74268 - Desktop Rust client core
15. #70272 - Session asset streaming
16. #70273 - Asset thumbnail probing
17. #70274 - Session asset indexing
18. #75745 - Workflow mining
19. #75498 - Archived session wake fix
20. #63160 - Glob dependency update

The CLI interface is seeing active maintenance with the JSONC fix, credential masking improvements, and service pid verification all being addressed. Desktop integration is progressing through the Rust client core adoption and asset streaming features. Schema validation and usage dialog refinements are also in flight.

The compaction system is being actively developed with both threshold configuration and skill persistence handling being implemented. Workflow mining capabilities are emerging to automate repetitive patterns, while session management improvements cover unread state tracking and proper handling of archived sessions.
</think>


# OpenCode Community Digest

**Date:** 2026-12-24
**Repository:** github.com/anomalyco/opencode

---

## 1. Today's Highlights

The OpenCode community sees significant activity on two fronts: the **preview release of opencode-native v0.1.0-preview.9** brings a new Rust-based terminal client, while the team addresses long-standing free tier reliability issues with a dedicated tracking issue now exceeding 500 comments. Several critical bug fixes landed across CLI, MCP, and session management components.

---

## 2. Releases

### opencode-native v0.1.0-preview.9
A new terminal client for OpenCode written in Rust has reached preview status. It replicates the functionality of the existing TUI while using the same server infrastructure. Currently tested on Linux x64 with CI coverage for Windows; macOS testing is noted as incomplete.

📎 **Release:** `cli-rs-v0.1.0-preview.9`

---

## 3. Hot Issues

| # | Issue | Key Points | Comments | 👍 |
|---|-------|------------|----------|-----|
| #59387 | **[zen] Free tier issues: read this first** | The primary tracking issue for free tier problems has become the most active discussion in the repository. Users report "Free usage exceeded" errors persisting past reset times. | 511 | 37 |
| #48991 | **Configurable model fallback on transient errors** | Feature request to implement automatic model switching when errors or timeouts occur, superseding earlier proposals and incorporating lessons from a closed PR. | 14 | 5 |
| #75500 | **MCP client has no per-request timeout** | Critical bug: MCP tool calls can hang indefinitely when server connections die mid-request, wedging all queued operations. | 11 | 0 |
| #56218 | **`opencode -m` no longer works on root command** | v2 CLI regression: the `-m` flag that worked in v1 for model selection is no longer accepted on the root command. | 8 | 7 |
| #75727 | **Free quota UI: prompt disappears, error merges into message** | When free daily quota exhausts during streaming, the user's prompt vanishes and error messages corrupt the conversation history. | 6 | 0 |
| #64070 | **Model tiers (smart, cheap, fast)** | Feature request to categorize models into usage tiers enabling smarter automatic model selection based on task requirements. | 5 | 1 |
| #70130 | **Extend model roles with reusable roles and ordered fallbacks** | Requests extending the experimental Roles feature to support reusable role definitions and ordered fallback chains. | 4 | 1 |
| #75762 | **Console Usage Dashboard has >1 hour delay** | Budget management reliability impacted: the `/usage/me?range=24h` endpoint shows 1+ hour lag versus documented 1-minute expectation. | 3 | 0 |
| #75768 | **opencode-native service restart fails after clock correction** | The new Rust client cannot restart services when system clock adjustments invalidate process start-time validation. | 2 | 0 |
| #75765 | **Claude Agent reuses processes after account changes** | Security/concurrency issue: Claude Code processes aren't invalidated when external authentication identity changes. | 3 | 0 |

---

## 4. Key PR Progress

| # | PR | Description | Status |
|---|-----|-------------|--------|
| #75770 | **fix(cli-rs): ask the service for its pid when Linux start-time check fails** | Fixes #75768 by querying the service PID directly instead of relying on potentially stale start-time comparisons after clock corrections. | Open |
| #75685 | **feat(core): mark a session unread on the server** | New feature: session unread status now persists server-side, showing unread indicators across all client apps until reopened. | Open |
| #75745 | **feat(core): mine recurring workflows into skill candidates** | Agents will automatically detect and propose skills for repetitive multi-step procedures (build→test, deploy checks, etc.). | Open |
| #74268 | **feat(desktop): opt into shared Rust client core** | Desktop application integrates the new `client-core-rs` component for improved code sharing. | Open |
| #65871 | **feat(core): local server identity and auth options** | First step toward multi-user login: introduces `server_user` and `server_session` state options. | Open |
| #70272 | **feat(server): stream session asset content and issue session tickets** | New API endpoint for streaming session assets with batch-ticket support for scoped access. | Open |
| #75679 | **fix(tui): say "Search limits" in /usage dialog** | Minor UI fix: usage dialog search placeholder now correctly says "Search limits" instead of "Search models". | Closed |
| #75649 | **fix(core): avoid referencing disabled models tool in hints** | Prevents errors when `plugins: ["-opencode.tools"]` disables the models tool but other tools still reference it. | Closed |
| #75760 | **feat(core): context-size compaction thresholds** | Implements model-dependent compaction thresholds, adjusting the buffer percentage based on each model's input window. | Closed |
| #75761 | **Publish/skill adherence** | Ensures loaded skills survive compaction by preserving path, list entries, and references. | Closed |

---

## 5. Developer Pain Points

The following patterns emerged from high-frequency issue submissions:

**Free Tier Reliability (#59387, #75727, #68532, #75759)**
- Daily message limits not resetting as documented
- UI corruption when quotas exhaust during streaming
- Persistent 400 errors on certain free models past token thresholds

**CLI Usability Regressions (#56218, #75731)**
- v2 removed the convenience `-m` flag from root command
- CLI requires git repository context, breaking non-git workflows

**MCP Integration Issues (#75500, #17535)**
- No per-request timeouts causing indefinite hangs
- Excalidraw diagrams not rendering inline in Desktop chat

**Session Management (#70367, #75693, #67767)**
- Auto-compaction loops occurring too frequently despite large context windows
- Background task completions stuck in inbox when wake events are no-ops
- Device pairing failures on Windows without actionable error messages

**Web UI Polish (#75734, #75655, #74339)**
- Missing scroll inertia in canvas-based rendering
- Text overlap issues on high-DPI Windows displays
- Vimium keyboard navigation regressions in Firefox

---

## 6. Feature Request Trends

| Theme | Related Issues | Community Interest |
|-------|----------------|-------------------|
| **Intelligent Model Fallback** | #48991, #67686, #64070, #70130 | Multiple proposals for automatic model switching on errors, timeouts, or based on task complexity |
| **Enhanced Session Unread/Notifications** | #75685, #75753 | Users want visible progress for background updates and reliable unread state |
| **Markdown & Rich Content Rendering** | #74288, #17535, #75734 | Consistent rendering of markdown, diagrams, and scroll behavior across platforms |
| **Plugin UI Contract Parity** | #74394, #75691 | Developers request host-side timeline primitives for plugin consistency |
| **Workflow Automation** | #75745 | Mining recurring patterns into suggested skills addresses "re-learn same procedures" frustration |

---

*Digest generated from github.com/anomalyco/opencode activity on 2026-12-24*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to generate a Pi community digest for 2026-12-24 based on the GitHub data provided. Let me analyze the data and structure it according to the requested format.

Let me break down the data:

**Latest Releases (last 24h):** None

**Latest Issues (updated in last 24h):** 50 items total, showing top 30 by comment count

**Latest Pull Requests (updated in last 24h):** 11 items total

**Latest Discussions (updated in last 24h):** 10 items total

Now I need to create a structured digest with:
1. Today's Highlights
2. Releases (omit if none)
3. Hot Issues (10 noteworthy)
4. Key PR Progress (10 important)
5. Hot Discussions (grouped by category)
6. Feature Request Trends
7. Developer Pain Points

Let me analyze the most significant items:

**Top Issues by comment count:**
1. #7547 - Windows support question (105 comments) - very active discussion about Windows usage
2. #10956 - Cache warming "idle" bug (24 comments) - important for session behavior
3. #9656 - Mouse wheel scrolling bug (17 comments) - Windows + Zellij issue
4. #12150 - Invalid codemode call bug (8 comments)
5. #11376 - Anthropic tool removal bug (5 comments) - CLOSED
6. #13454 - Pi Roam iOS sign-in (5 comments) - CLOSED
7. #10536 - Virtual model cache warming (5 comments)
8. #13485 - MCP headers and OAuth support (4 comments)
9. #13204 - Model updates (4 comments) - CLOSED
10. #13600 - Roam scroll on typing (3 comments) - CLOSED
11. #13504 - npm plugin issue (3 comments) - CLOSED


12. #13258 - Durable extension work (3 comments)
13. #10683 - OpenAI OAuth model picker (3 comments) - CLOSED
14. #11925 - Clear context command (3 comments) - CLOSED
15. #11552 - Tool-result image formats (3 comments)
16. #12651 - MCP skills extension (2 comments, 8 👍)
17. #13484 - Roam terminal for plugins (2 comments)
18. #13609 - UI calmer/consistency (2 comments) - CLOSED
19. #13608 - Roam model variant sign-in (2 comments)

Looking at the pull requests, I see several focused on UX improvements and bug fixes. PR #13590 addresses reduced motion accessibility concerns, while #13580 fixes a markdown rendering issue. The session tree search feature in #9157 appears to be a significant usability enhancement. There's also work on model provider ranking and interface organization in #13566 and #13565, plus composer improvements in #13430. Some foundational work around environment management and IME handling is also underway.

The discussions reveal strong community interest in plugin ecosystems and workflow integration, with users exploring framework ports, testing harnesses, and native applications like PiTask that build on Pi. There's particular focus on extending Pi's capabilities through virtual memory systems, safety mechanisms, and Telegram integration.

The conversation also surfaces demand for charting capabilities, inter-agent handoff protocols, and better session management. Windows compatibility and UI polish remain persistent pain points, while the community is actively pushing for richer plugin APIs, more sophisticated session control, and deeper platform integrations.
</think>


# Pi Community Digest — 2026-12-24

---

## Today's Highlights

The Pi community saw active development across Pi Roam, with multiple UI refinements and bug fixes merged in the last 24 hours. A critical discussion on Windows support (#7547) continues to drive engagement with 105 comments, reflecting strong user demand for better cross-platform guidance. Several new "Show & Tell" projects demonstrate growing ecosystem maturity, including PiTask (native macOS client) and pi-stack (virtual-memory runtime for local models).

---

## Releases

*No new releases in the last 24 hours.*

---

## Hot Issues

| # | Issue | Key Points | Community Response |
|---|-------|------------|-------------------|
| [#7547](https://github.com/earendil-works/pi/issues/7547) | **[Windows] How do you use Pi on windows?** | Active discussion on Windows usage patterns and pain points; 105 comments | High engagement; community seeking clarity on supported Windows workflows |
| [#10956](https://github.com/earendil-works/pi/issues/10956) | `cacheWarming: "idle"` stops silently on custom messages | Cache warming never fires when extensions handle `turn_end` with compaction messages; 507 events all at probability 1 | Affects production users; root cause identified in `cacheCon` handling |
| [#9656](https://github.com/earendil-works/pi/issues/9656) | Mouse wheel scrolls prompt history instead of transcript (Windows + Zellij) | Fullscreen + Zellij + Alacritty causes incorrect scroll behavior; direct terminal works | Reproducible only in specific multiplexer setup; 17 comments |
| [#12150](https://github.com/earendil-works/pi/issues/12150) | Invalid codemode call poisons session | Malformed tool call `{ "": "" }` correctly rejected locally but may affect session state | 8 comments; potential state corruption concern |
| [#10536](https://github.com/earendil-works/pi/issues/10536) | Cache warming stops for virtual models | Sessions using `registerVirtualModel` never refresh cache warming | Extension router users impacted; 5 comments |
| [#12651](https://github.com/earendil-works/pi/issues/12651) | Load skills from MCP servers | Proposal to support MCP skills extension (`io.modelcontextprotocol/skills`) | 8 👍; bridges MCP ecosystem to Pi skills |
| [#11552](https://github.com/earendil-works/pi/issues/11552) | Recoverable handling of unsupported tool-result image formats | Validate unsupported MIME types before submission; provide text fallback | Proposing core enhancement; contributor ready to PR |
| [#13258](https://github.com/earendil-works/pi/issues/13258) | Durable extension work at run boundaries | Request for Durable to wait for extension work even on run failure or Stop | Enables Git snapshot undo/redo extensions |
| [#13485](https://github.com/earendil-works/pi/issues/13485) | `mcp.json` support headers and OAuth client | Request for declarative MCP server config including `headers` with `!command` values | Aligns Roam with CLI MCP config capabilities |
| [#13484](https://github.com/earendil-works/pi/issues/13484) | Let plugins open a terminal running a command | Plugin API to open Terminals pane for keybindings (e.g., neovim) | 2 comments; enhances extensibility |

---

## Key PR Progress

| # | PR | Summary | Status |
|---|-----|---------|--------|
| [#13590](https://github.com/earendil-works/pi/pull/13590) | `chore(pi-roam): bump elanor-react to 0.3.2` | Bumps dependency for reduced-motion streaming fix | Closed |
| [#13582](https://github.com/earendil-works/pi/pull/13582) | `fix(pi-roam): skip answer footer fade with reduced motion` | Copy/Quote/timestamp appear immediately when Reduce Motion enabled | Closed |
| [#13580](https://github.com/earendil-works/pi/pull/13580) | `fix(pi-roam): update elanor-markdown to 0.3.1` | Pins `marked-cjk-friendly` to 0.1.3; fixes bold/italic rendering | Closed |
| [#13566](https://github.com/earendil-works/pi/pull/13566) | `feat(pi-roam): list Radius and OpenRouter first` | Ranks preferred providers ahead of others in add dialog | Closed |
| [#13565](https://github.com/earendil-works/pi/pull/13565) | `feat(pi-roam): support interface sort keys` | Adds `sortKey` ordering to `InterfaceHeading` for customizable ordering | Closed |
| [#13430](https://github.com/earendil-works/pi/pull/13430) | `feat(pi-roam): narrow composer shows context as bar alone` | Hides token counts in narrow composer (<40rem) for cleaner mobile UI | Closed |
| [#13559](https://github.com/earendil-works/pi/pull/13559) | `fix(pi-roam): guard key after input method composition` | Prevents false Send/Queue on IME composition keys | Closed |
| [#13554](https://github.com/earendil-works/pi/pull/13554) | `fix(pi-roam): ignore IME Enter and Escape keys` | Handles WebKit `compositionend` edge case across all input fields | Open |
| [#13603](https://github.com/earendil-works/pi/pull/13603) | `feat(timeouts): make hard-coded timeouts configurable` | Makes startup/request timeouts configurable; solves credential command delays | Closed |
| [#9157](https://github.com/earendil-works/pi/pull/9157) | `fix(coding-agent): render session tree search cursor` | Adds cursor block to Type to search input in Session Tree | Closed |

---

## Hot Discussions

### Show & Tell

| # | Discussion | Summary |
|---|------------|---------|
| [#13553](https://github.com/earendil-works/pi/discussions/13553) | **PiTask — Native macOS (SwiftUI) task workspace** | Pure native macOS client built on `pi --mode rpc` with task harness for multi-agent workflows |
| [#13429](https://github.com/earendil-works/pi/discussions/13429) | **A harness that makes your coding agent prove it ran tests** | Template harness that verifies exit codes and approval gates; turns "done" into machine verdict |
| [#13241](https://github.com/earendil-works/pi/discussions/13241) | **pi-stack — Virtual-memory runtime for local models** | Self-hosted stack keeping local coding agents working across hours-long sessions |
| [#10432](https://github.com/earendil-works/pi/discussions/10432) | **Threshold — Project-rooted harness** | Local harness for continuing projects across independent Pi sessions with checkpoints |
| [#13581](https://github.com/earendil-works/pi/discussions/13581) | **PressPlot v0.2.1 — SVG chart engine as Pi package** | Zero-dependency deterministic chart/infographic engine with native Pi package entry point |

### Ideas / Feature Requests

| # | Discussion | Summary |
|---|------------|---------|
| [#3373](https://github.com/earendil-works/pi/discussions/3373) | **Which plugins/add-ons do you enjoy?** | Community plugin preferences thread; 22 comments, 9 👍 |
| [#1452](https://github.com/earendil-works/pi/discussions/1452) | **How to port frameworks into pi?** | Discussion on replicating workflows like "get-shit-done" orchestration |
| [#13575](https://github.com/earendil-works/pi/discussions/13575) | **Pi sessions in group chat where past messages can change** | Telegram integration question on session management boundaries |
| [#277](https://github.com/earendil-works/pi/discussions/277) | **Leash – Safety hook blocking dangerous commands** | Security hook sandboxing file system access; blocks destructive git ops |

### Technical Deep-Dive

| # | Discussion | Summary |
|---|------------|---------|
| [#13275](https://github.com/earendil-works/pi/discussions/13275) | **pi-n — How agents hand off code without supervisor model** | Compile mode approach where each agent gets decisions/criteria directly; avoids summarization token cost |

---

## Feature Request Trends

1. **Enhanced MCP Integration** — Community requests for MCP skills loading (#12651), header support in `mcp.json` (#13485), and OAuth client configuration
2. **Durable Extension Lifecycle** — Strong interest in extension work executing at run boundaries, even on failure (#13258)
3. **UI/Accessibility Improvements** — Multiple PRs addressing reduced-motion, IME handling, and narrow composer layouts
4. **Cross-Platform Refinements** — Windows support clarity (#7547), Zellij compatibility (#9656), Docker host binding (#13534)
5. **Session Management APIs** — Requests for controllable compaction (#13584), paginated file discovery (#13586), and session tree search (#9157)
6. **Tool Result Handling** — Recoverable image format validation (#11552) and codemode robustness (#12150)
7. **Provider/Model Enhancements** — Model variant handling, OpenAI OAuth picker fixes (#10683), and model allowlist updates (#13204)

---

## Developer Pain Points

1. **Windows Developer Experience** — Unclear guidance on supported Windows workflows creates friction; community requesting consolidated documentation (#7547, 105 comments)
2. **Cache Warming Edge Cases** — `cacheWarming: "idle"` silently fails with virtual models, custom messages, or compaction contexts (#10956, #10536)
3. **IME Input Handling** — WebKit composition events causing false key triggers across multiple input fields (#13559, #13554)
4. **Plugin Installation on macOS** — npm plugins fail due to bundled runtime lacking npm; workaround requires PATH access (#13504)
5. **Reduced Motion Behavior** — Streaming text hidden until completion contradicts accessibility intent; fixed in recent PRs (#13576, #13590)
6. **Markdown Rendering Regression** — Obsidian/Zed/VSCode/Cursor links stopped being clickable in 1.11.0 (#13570)
7. **Hard-Coded Timeouts** — Credential commands exceeding 10s timeout cause provider disappearance; now configurable (#13603)
8. **IME Composition Race** — Input method composition causing cursor jump after first keystroke (#13528)

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>Let me analyze the GitHub data provided and create a structured digest for the Qwen Code community on 2026-12-24.

Let me organize the data:

**Releases:** None in last 24h

**Issues (top by comment count):**
1. #20783 - Main CI failed: E2E Tests (CLOSED) - 139 comments
2. #21166 - Main CI failed: Managed Agent gate (OPEN) - 66 comments
3. #20962 - proposal(managed-agent): load-test per-Turn Session locks (OPEN) - 61 comments
4. #22101 - Main CI failed: Qwen Code CI (CLOSED) - 18 comments
5. #19476 - tracking(serve): move qwen serve into its own package (CLOSED) - 14 comments
6. #21906 - proposal(managed-agent): schedule Hosted Turns fairly across tenants (OPEN) - 11 comments
7. #11847 - Session recap always in English (CLOSED) - 7 comments
8. #21902 - Bun AOT Preview Stage 2 (OPEN) - 6 comments
9. #21907 - proposal(managed-agent): reduce journal transaction costs (CLOSED) - 6 comments
10. #21805 - Feature request: chunked compaction (OPEN) - 5 comments
11. #15576 - bug(loop): loop_wakeup one-shot silently missed (CLOSED) - 5 comments
12. #21886 - Background task notifications in wrong session (OPEN) - 5 comments
13. #22071 - Main CI failed: Managed Agent gate (CLOSED) - 4 comments
14. #13908 - Web Shell 4-5 split panes exhaust connection pool (CLOSED) - 4 comments
15. #12576 - Web Shell bound sessions absent from list (CLOSED) - 4 comments


16. #17054 - Interactive inline comments for Plan Mode (CLOSED) - 4 comments
17. #22193 - chore(web-shell): simplify Goal Stages UI (OPEN) - 3 comments
18. #21046 - follow-up(mcp): split-out lifecycle changes (OPEN) - 3 comments
19. #15447 - ci: review-pr checks fail (OPEN) - 3 comments
20. #15407 - qqbot: deferred items from #13882 (OPEN) - 3 comments
21. #21638 - feat(memory): prevent append-only dated run logs (CLOSED) - 3 comments

I'm tracking a mix of closed and open issues with varying engagement levels. The Managed Agent gate failures appear frequently, while performance optimization proposals around load testing and transaction costs are getting significant attention. Web Shell UI refinements and CI reliability fixes are also prominent in the recent discussions.

Several bug fixes have landed recently—session recap localization, loop wakeup behavior, connection pool exhaustion, and session list visibility. A major architectural refactor is moving the serve component into its own package, and there's ongoing work to improve session recap language handling and add interactive inline comments for Plan Mode documentation.

Feature work includes chunked compaction for memory management, Bun AOT Preview improvements, fair scheduling of hosted turns across tenants, per-turn session lock load testing, and memory extraction optimization to prevent unbounded run log growth.

Performance initiatives target reducing journal transaction overhead, minimizing repeated history allocations, optimizing hosted harness CPU usage for chunked model streams, and batching fairness during traffic bursts. UI and UX improvements span goal stages simplification, MCP lifecycle management, and background task notification routing.

Web Shell enhancements add global contextual read-only AI assistance, reply selection with quote chips and source navigation, worktree session migration between workspaces, and team collaboration panels. PR #21898 introduces scheduled task webhooks with delivery logs and templates, while #21974 implements read-only workspace tool restrictions for private turns.

Additional PRs layer in isolated native restricted thread handling (#21960), a managed-local worker-gateway launcher (#22046), CI proxy verification (#22195), and a Bun AOT macOS ARM64 release lane (#22206). Core improvements include PR conflict detection (#21946), autofix CI capabilities (#21372), worker-gateway status clamping (#22081), dictation draft review requirements (#22204), and MCP lifecycle refinements (#21046). An event inbox ask AI drawer (#21981) and SSH_LOCAL session worktree support (#21766) expand the platform's flexibility, with behavior records (#22119) and experimental goal stages UI consolidation (#22207) also included.
</think>


# Qwen Code Community Digest — 2026-12-24

---

## 1. Today's Highlights

The Qwen Code project is seeing significant momentum in **multi-tenant performance optimization** — three linked proposals (#20962, #21906, #21907) are advancing a measurement-first plan to address session lock contention and fair scheduling under load in the Managed Agent Server. On the CI side, multiple gate failures across E2E Tests and Managed Agent are drawing heavy triage attention, while the Web Shell team is actively trimming the experimental Goal Stages UI surface after initial dogfooding.

---

## 2. Releases

**No new releases in the last 24 hours.**

---

## 3. Hot Issues

| # | Title | Why It Matters | Community Reaction |
|---|-------|----------------|-------------------|
| [#20783](https://github.com/QwenLM/qwen-code/issues/20783) | **Main CI failed: E2E Tests** | The highest-traffic issue (139 comments) reports a provisional E2E failure that was later covered by a subsequent run, but surfaced broader CI reliability questions. | Active triage by the bot; community watching for regression patterns. |
| [#21166](https://github.com/QwenLM/qwen-code/issues/21166) | **Main CI failed: Managed Agent gate** | A persistent Managed Agent gate failure (66 comments) affecting `ManagedWorkspaceAdmissionTest` indicates potential trust-model or admission logic instability. | High priority; needs-triage label applied; multiple CI runs affected. |
| [#20962](https://github.com/QwenLM/qwen-code/issues/20962) | **proposal: load-test per-Turn Session locks** | Proposes a multi-session load test to identify row-lock and connection-pool saturation points under high concurrency — foundational for the entire Managed Agent perf roadmap. | Strong interest (61 comments); aligned with two sister proposals (#21906, #21907). |
| [#21906](https://github.com/QwenLM/qwen-code/issues/21906) | **proposal: schedule Hosted Turns fairly across tenants** | A P1 feature request to ensure small tenants remain responsive during burst batches from large tenants — directly addresses multi-tenant fairness. | Active discussion; tied to #20962 measurement plan. |
| [#21902](https://github.com/QwenLM/qwen-code/issues/21902) | **Bun AOT Preview Stage 2** | Follow-up to the initial Linux x64 Bun AOT preview; requests CI guardrails, archive size optimization, and multi-platform expansion including macOS ARM64. | Community-driven; multiple contributors engaged. |
| [#11847](https://github.com/QwenLM/qwen-code/issues/11847) | **Session recap always generated in English** | Long-standing i18n gap where the `recap:` summary ignores the user's conversation language — now closed, indicating resolution. | Closed with fix; user satisfaction evident. |
| [#21805](https://github.com/QwenLM/qwen-code/issues/21805) | **Feature request: chunked compaction** | Requests a staged compaction path in `ChatCompressionService` when history exceeds the model's context window — critical for long coding sessions. | Feature request with clear technical scope; under discussion. |
| [#21886](https://github.com/QwenLM/qwen-code/issues/21886) | **Background task notifications delivered to wrong session** | A session-isolation bug where `<task-notification>` turns leak across project boundaries — a data integrity concern. | P2 priority; needs-information status; reproducible scenario provided. |
| [#22193](https://github.com/QwenLM/qwen-code/issues/22193) | **chore: simplify and slim down experimental Goal Stages UI** | Post-dogfooding cleanup of the Goal Stages inspector — ~9,690 lines added in #22115 are under review for modularization. | Directly actionable; a companion PR (#22207) is already open. |
| [#22198](https://github.com/QwenLM/qwen-code/issues/22198) | **bug: session triage sends batches after workspace trust revocation** | Security-sensitive bug where `qwen serve` continues dispatching batches to the model after workspace trust is revoked — potentially leaks context. | P2 security bug; opened today with clear repro steps. |

---

## 4. Key PR Progress

| # | Title | What It Does | Status |
|---|-------|--------------|--------|
| [#21898](https://github.com/QwenLM/qwen-code/pull/21898) | **feat(serve): add scheduled task webhook triggers, delivery logs, and starter templates** | Introduces webhook-based trigger support for scheduled tasks, with delivery logging and starter templates for common patterns. | Open; active development. |
| [#21974](https://github.com/QwenLM/qwen-code/pull/21974) | **feat(inbox): add read-only-workspace tool ceiling for private restricted turns** | Phase 2 of the Event Inbox stack; enforces a tool ceiling for read-only workspaces in restricted turns, improving security isolation. | Open; stacked PR. |
| [#21946](https://github.com/QwenLM/qwen-code/pull/21946) | **feat(serve,sdk,web-shell): improve PR conflict detection, preflight, pre-compression, and prompt alignment** | Comprehensive PR conflict UX improvements across CLI, SDK, and Web Shell — covers preflight checks, pre-compression, and prompt alignment. | Open; large-test-approved. |
| [#22046](https://github.com/QwenLM/qwen-code/pull/22046) | **feat(serve,cli): add opt-in managed-local worker-gateway launcher** | Adds an opt-in managed-local worker-gateway supervisor with clean lifecycle wiring and enhanced status display. | Open; integrates with #22081. |
| [#22081](https://github.com/QwenLM/qwen-code/pull/22081) | **fix(worker-gateway): harden reply status clamping, poll connectionId, CLI env validation** | Post-merge hardening of the NAT worker gateway; addresses five edge-case failures found during adversarial auditing. | Open; critical stability fix. |
| [#22195](https://github.com/QwenLM/qwen-code/pull/22195) | **fix(ci): pin verify proxy from workflow_sha and enable OpenAI pool on pr-review** | Fixes proxy version-skew on stacked PRs and extends the validated OpenAI pool routing with 429 failover to the PR review lane. | Open; CI reliability improvement. |
| [#22206](https://github.com/QwenLM/qwen-code/pull/22206) | **feat(bun-aot): add signed and notarized macOS arm64 preview release lane** | Extends the Bun AOT preview release workflow to include a signed, Apple-notarized macOS ARM64 artifact alongside existing Linux builds. | Open; platform expansion. |
| [#22207](https://github.com/QwenLM/qwen-code/pull/22207) | **chore(web-shell): simplify and slim down experimental Goal Stages UI** | Extracts the four-tab Goal inspector into dedicated modules; reduces coupling without changing user-facing behavior. | Open; self-reviewed. |
| [#21766](https://github.com/QwenLM/qwen-code/pull/21766) | **feat(managed-agent): support session worktrees on SSH_LOCAL storage** | Enables isolated per-session Git worktrees on configured Linux and macOS SSH remotes, with live visual verification. | Open; strong visual evidence provided. |
| [#22188](https://github.com/QwenLM/qwen-code/pull/22188) | **feat(web-shell): add reply selection quote chips and source jump** | Adds a lightweight quote-chip interaction: select text in any completed reply, click **Quote**, and send an expanded self-contained quote to the model. | Open; user experience enhancement. |

---

## 5. Hot Discussions

*No discussion data was provided in the data source.*

---

## 6. Feature Request Trends

Based on issue and PR activity over the last 24 hours, the following themes dominate:

| Trend | Description | Evidence |
|-------|-------------|----------|
| **Multi-tenant Managed Agent perf** | A coordinated effort (3 linked proposals) to measure and reduce lock contention, connection-pool waits, and scheduling unfairness during burst batches. | [#20962](https://github.com/QwenLM/qwen-code/issues/20962), [#21906](https://github.com/QwenLM/qwen-code/issues/21906), [#21907](https://github.com/QwenLM/qwen-code/issues/21907), [#22042](https://github.com/QwenLM/qwen-code/issues/22042), [#22043](https://github.com/QwenLM/qwen-code/issues/22043) |
| **Bun AOT multi-platform rollout** | The initial Linux x64 Bun AOT preview has passed P0/P1 qualification; Stage 2 adds CI guardrails, archive size limits, and macOS ARM64 support. | [#21902](https://github.com/QwenLM/qwen-code/issues/21902), [#22206](https://github.com/QwenLM/qwen-code/pull/22206) |
| **Event Inbox UX** | A large stacked PR chain (6+ layers) adding read-only AI drawers, behavior records, restricted thread creation, and bounded history backfill. | [#21981](https://github.com/QwenLM/qwen-code/pull/21981), [#21974](https://github.com/QwenLM/qwen-code/pull/21974), [#21960](https://github.com/QwenLM/qwen-code/pull/21960), [#22119](https://github.com/QwenLM/qwen-code/pull/22119) |
| **Memory & context management** | Requests for chunked history compaction, stable extraction windows, and prevention of append-only run-log proliferation. | [#21805](https://github.com/QwenLM/qwen-code/issues/21805), [#22142](https://github.com/QwenLM/qwen-code/issues/22142), [#21638](https://github.com/QwenLM/qwen-code/issues/21638) |
| **Web Shell UX refinement** | Post-dogfooding cleanup of experimental UI surfaces, quote-chip interactions, worktree session portability, and Agent Team panels. | [#22193](https://github.com/QwenLM/qwen-code/issues/22193), [#22207](https://github.com/QwenLM/qwen-code/pull/22207), [#22205](https://github.com/QwenLM/qwen-code/issues/22205), [#22188](https://github.com/QwenLM/qwen-code/pull/22188) |
| **CLI/serve modularization** | Ongoing effort to extract `qwen serve` into a standalone package to reduce coupling in the CLI package. | [#19476](https://github.com/QwenLM/qwen-code/issues/19476) |

---

## 7. Developer Pain Points

| Pain Point | Frequency | Impact |
|------------|-----------|--------|
| **CI gate flakiness** | High — multiple issues (#20783, #21166, #22071, #22101) in the last 24h | Blocks merges; wastes CI minutes; erodes confidence in the main branch. |
| **Managed Agent lock contention under load** | High — 5+ linked issues/PRs | Degrades multi-tenant responsiveness; requires measurement before fixes can land. |
| **MCP server re-enrollment removes tools from open sessions** | [#22146](https://github.com/QwenLM/qwen-code/issues/22146) | Silent breakage: tools disappear without error after a re-enable. |
| **Background task notifications cross session boundaries** | [#21886](https://github.com/QwenLM/qwen-code/issues/21886) | Data integrity issue; task output recorded in wrong project. |
| **Web Shell connection pool exhaustion at 4–5 panes** | [#13908](https://github.com/QwenLM/qwen-code/issues/13908) | Limits productivity for power users relying on split view. |
| **Inbox fails Bearer auth on Anthropic-compatible proxies** | [#22200](https://github.com/QwenLM/qwen-code/issues/22200) | Blocks third-party proxy users from using Inbox; auth header is hardcoded to `x-api-key`. |
| **Session triage continues after trust revocation** | [#22198](https://github.com/QwenLM/qwen-code/issues/22198) | Security risk: workspace context sent to model after trust revocation. |
| **CI review-pr checks fail with no failing step** | [#15447](https://github.com/QwenLM/qwen-code/issues/15447) | Misleading CI status; leaves `.qwen/tmp/review-pr-*` artifacts on runners. |

---

*Digest generated from GitHub data for [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) on 2026-12-24.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*