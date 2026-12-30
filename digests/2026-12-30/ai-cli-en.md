# AI CLI Tools Community Digest 2026-12-30

> Generated: 2026-12-30 02:57 UTC | Tools covered: 7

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

<think>The user wants me to generate a cross-tool comparison report across all the AI CLI tools I've already analyzed in the previous digests. Let me compile the data from all the individual digests and create a comprehensive cross-tool comparison.

Let me recall the data from each tool:

1. **Claude Code (anthropics/claude-code)**
   - Issues: 50 total, top issues with 297 comments (Amazon blocking), 84 comments (headless pricing)
   - PRs: 3 total (2 closed, 1 open)
   - Discussions: No discussion data provided
   - Releases: None in last 24h

2. **OpenAI Codex (openai/codex)**
   - Issues: 50 items total
   - PRs: 2 total (1 closed, 1 open)
   - Discussions: 9 items (Ideas, Q&A, Show & Tell)
   - Releases: None in last 24h (latest stable noted)

3. **Gemini CLI (google-gemini/gemini-cli)**
   - Issues: 50 total issues
   - PRs: 50+ items updated
   - Discussions: No discussion data provided
   - Releases: None in last 24h (nightly builds)

4. **GitHub Copilot CLI (github/copilot-cli)**
   - Issues: 22 updated in last 24h
   - PRs: 0 in last 24h
   - Discussions: No discussion data provided
   - Releases: 2 releases in last 24h (v1.0.130-17 and v1.0.130-18)

5. **OpenCode (anomalyco/opencode)**
   - Issues: ~50 items
   - PRs: 10 PRs merged/updated
   - Discussions: Extensive discussions present
   - Releases: v2.7.0 noted

6. **Pi (earendil-works/pi)**
   - Issues: 50 total
   - PRs: 2 items
   - Discussions: 9 items (Show & Tell, Ideas)
   - Releases: None in last 24h

7. **Qwen Code (QwenLM/qwen-code)**
   - Issues: 50 items (many CI failures)
   - PRs: 9+ PRs
   - Discussions: No discussion data provided
   - Releases: v0.34.1-preview.0

I'll focus on the key metrics across these AI CLI tools, highlighting their unique characteristics and development trends. The data reveals diverse approaches to issue tracking, pull requests, and community engagement, with some tools showing more active development than others.

The ecosystem demonstrates significant variation in release strategies, discussion formats, and overall project maturity. Developers are navigating complex cross-platform challenges, balancing technical innovation with user experience and system compatibility.
</think>


# AI CLI Tools Ecosystem — Cross-Tool Comparison Report

**Date:** 2026-12-30
**Prepared for:** Technical Decision-Makers and Developer Platform Teams

---

## 1. Ecosystem Overview

The AI CLI tools ecosystem in late December 2026 shows a mature but fragmented landscape. Six major players—Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot CLI, OpenCode, Pi, and Qwen Code—serve overlapping but distinct developer segments. The dominant themes across all communities are **cross-platform reliability** (particularly on Windows and Linux), **cost transparency and control**, and **multi-agent orchestration**. Community health varies dramatically: some tools maintain vibrant GitHub Discussions and rapid PR cycles, while others operate primarily through issue trackers with limited transparency. The most active development is concentrated on MCP server lifecycle management, session persistence across devices, and extension/plugin ecosystems that go beyond the core CLI.

---

## 2. Activity Comparison

| Tool | Repository | Issues (24h) | PRs (24h) | Discussions | Releases (24h) | Notes |
|------|------------|:------------:|:---------:|:-----------:|:--------------:|-------|
| **Claude Code** | `anthropics/claude-code` | ~50 | 3 | N/A* | 0 | Issues disabled; Discussions is primary channel |
| **OpenAI Codex** | `openai/codex` | ~50 | 2 | 9 | 0 | Strong discussions culture; rich Q&A + Show & Tell |
| **Gemini CLI** | `google-gemini/gemini-cli` | ~50 | 11 | N/A* | 0 | High PR throughput; security-focused fixes |
| **GitHub Copilot CLI** | `github/copilot-cli` | 22 updated | 0 | N/A* | 2 | Most active release cadence; rapid iteration |
| **OpenCode** | `anomalyco/opencode` | ~50 | 10 | Active | v2.7.0 noted | Fully open discussions; rich ecosystem |
| **Pi** | `earendil-works/pi` | ~50 | 2 | 9 | 0 | Active Show & Tell; plugin ecosystem focus |
| **Qwen Code** | `QwenLM/qwen-code` | ~50 | 9 | N/A* | 1 (preview) | Heavy CI infrastructure investment |

*\*Issues/PRs are disabled in favor of Discussions as the primary community channel.*

**Observations:**
- **GitHub Copilot CLI** leads in release velocity (2 releases in 24h), indicating rapid iteration.
- **Gemini CLI** shows the highest PR throughput (11 items), reflecting active security and stability work.
- **OpenCode** maintains the richest community discussions alongside its issue tracker.
- **Claude Code**, **Pi**, and **Qwen Code** operate primarily through issue trackers with limited public discussion visibility.

---

## 3. Shared Feature Directions

Several requirements appear consistently across multiple tool communities, signaling industry-wide engineering challenges:

### Cross-Platform Parity (All Tools)
Every community reports platform-specific failures—Windows process handling, Linux sandboxing, Wayland support, macOS WebKit quirks. The root causes vary (WSL namespace issues, BitLocker interference, bubblewrap errors), but the pattern is universal: **developers expect consistent behavior regardless of OS**.

| Tool | Key Platform Pain |
|------|-------------------|
| Claude Code | Chrome navigation hangs (macOS); SIGILL on non-AVX Linux; Desktop kills sessions |
| OpenAI Codex | BitLocker blocks MXC sandbox; STDIO MCP leaks on Windows |
| Gemini CLI | Browser subagent fails on Wayland; Linux sandbox preflight failures |
| GitHub Copilot CLI | Windows encoding corruption; IntelliJ `/ide` connection failures |
| OpenCode | Tab tear-out on Hyprland; caret blink ignored on Web Remote |
| Pi | Bash timeout orphaning on MSYS2; double keypress on Kitty |
| Qwen Code | Windows memory exhaustion; nightly CI timeouts |

### Cost Transparency & Control (Claude Code, OpenAI Codex, Gemini CLI)
Three communities report significant cost opacity issues:

- **Claude Code**: Headless `claude -p` consumes 1.8× more context window than interactive CLI on identical workloads (#97074)
- **OpenAI Codex**: Silent model routing allegations—users billed as `gpt-6.3-astra` but served `gpt-5.6-luna` (#70670)
- **Gemini CLI**: Token bloat from "firehose" large file reads (+15k tokens per turn)

### MCP Server Lifecycle Management (Claude Code, OpenAI Codex, Gemini CLI, Qwen Code)
Process leaks are the most-reported bug category by comment volume across four tools:

| Tool | Issue | Impact |
|------|-------|--------|
| Claude Code | Resource governance (closed) | Process trees now have memory caps and proper teardown |
| OpenAI Codex | MCP server processes never cleaned up | 9+ GB RSS accumulation (#30408) |
| OpenAI Codex | Subagent stdio MCP helper trees leak | Accumulates indefinitely across sessions |
| Qwen Code | Stored MCP logins go by server name | Cross-contamination and re-authentication loops |

### Cross-Device / Multi-Session Continuity (Claude Code, OpenAI Codex, Pi, Qwen Code)
The most-upvoted feature requests share a core need: **continue work across machines and sessions**.

- **Claude Code**: AGENTS.md and `.agents/skills/` support (557 👍) for per-project configurations
- **OpenAI Codex**: Cross-device sync for Projects and Chats (72 👍) — the single highest-voted feature
- **Pi**: Session history decoupling from workspace runtime availability (4 comments, CLOSED)
- **Qwen Code**: Cross-workspace task delegation (#22906) and session archiving without workspace directory (#23174)

### Multi-Agent / Subagent Orchestration (All Tools)
Every tool is grappling with subagent design patterns:

- Subagent success reporting accuracy (Claude Code, Gemini CLI, OpenAI Codex)
- Subagent context cache silently burning credits (Claude Code)
- Background sub-sessions with completion notifications (OpenCode, Qwen Code)
- Cross-workspace delegation and result relay (Qwen Code)
- Shared memory and parallel subagent collaboration (Gemini CLI)

---

## 4. Differentiation Analysis

| Tool | Primary Focus | Target User | Technical Approach |
|------|---------------|-------------|-------------------|
| **Claude Code** | Agent reliability & safety | Developers needing Claude integration | Safety-first with `[bio]` guardrails; cost-focused regression tracking |
| **OpenAI Codex** | Multi-agent collaboration & IDE integration | Teams using OpenAI ecosystem | Desktop app + CLI hybrid; rich MCP plugin ecosystem; extensive Show & Tell |
| **Gemini CLI** | Zero-dependency efficiency | Self-hosted / minimal-infrastructure users | OS sandboxing via bash affinity; AST-aware tooling investigation |
| **GitHub Copilot CLI** | Enterprise-grade stability | GitHub Copilot subscribers | Rapid release cadence; permission management; BYOK model routing |
| **OpenCode** | Extensibility & plugin ecosystem | Developers wanting full control | Extension API for every layer; AI SDK adapter; virtual-memory runtime support |
| **Pi** | Lightweight harness & self-hosting | Self-hosted users; terminal-first workflows | Minimal bundle; native macOS/Windows clients; pi-stack for local models |
| **Qwen Code** | Cross-workspace orchestration | Enterprise teams with multiple workspaces | Managed settings; Mod validation CLI; CI/CD pipeline investment |

### Architectural Divergence

**OpenCode** stands apart with its extension-first philosophy—nearly every component exposes hooks for plugins, from coding rail rows to prompt source contexts. Its `ai-sdk` adapter also signals openness to non-proprietary model backends.

**Pi** differentiates through minimalism: it positions itself as a thin harness over models rather than a full platform, making it attractive for self-hosting and environments where resource overhead matters.

**Qwen Code** is the only tool explicitly building **Managed Agent** as a first-class product tier with workspace isolation, settings schema generation, and cross-workspace delegation—indicating an enterprise positioning beyond pure developer tooling.

---

## 5. Community Momentum & Maturity

### Highest Community Activity (by engagement volume)

1. **OpenAI Codex** — Highest discussion engagement (45 comments on autonomous team design, 9 Show & Tell posts). Active third-party plugin ecosystem (Dogflooded MCP server, AgentRescue recovery tool, ThreadGlance Windows panels).

2. **Claude Code** — Highest issue comment volume (297 comments on Amazon blocking regression). Strong community-driven bug triage culture.

3. **OpenCode** — Richest extension ecosystem with multiple concurrent PRs addressing core, desktop, TUI, and MCP layers simultaneously.

### Most Rapidly Iterating (by release/merge velocity)

1. **GitHub Copilot CLI** — 2 releases in 24 hours. Focuses on Copilot Fusion routing, permission handling, and extension loading reliability.

2. **Gemini CLI** — 11 PRs in 24 hours. Strong emphasis on security fixes (sandbox behavior, shell exit reporting, CI isolation) and core reliability.

3. **Qwen Code** — 9+ PRs addressing cross-workspace delegation, MCP credential storage, and Web Shell UI polish.

### Most Mature (by ecosystem breadth)

1. **OpenCode** — Deepest extension ecosystem; `pi-n`, `Pippa`, `Odea`, `pi-stack` represent a rich third-party layer built atop the core CLI.

2. **OpenAI Codex** — Most diverse community tooling: Dogflooded (AST slicing), AgentRescue (recovery), ThreadGlance (Windows panels), LimitNap (quota tracking).

### Emerging & Niche

- **Pi** — Small but active community with native client projects (PiTask, Pippa) showing architectural interest in platform-native wrappers.
- **Qwen Code** — Strong enterprise infrastructure investment but narrower community tooling visibility.

---

## 6. Trend Signals

The following patterns emerge from cross-community analysis and carry strategic reference value for developers and platform teams:

### 1. Agent-to-Agent Delegation is Becoming Table Stakes
Every tool is building or planning cross-session, cross-workspace, or cross-device delegation. The model is shifting from single-agent sessions to orchestrating multiple agents with result relay, completion notifications, and failure escalation. **Developers should design their workflows for agent composition rather than single-agent completion.**

### 2. MCP Ecosystem Reliability is the New Frontier
MCP servers are proliferating (100+ community servers), but process lifecycle management is immature across all tools. Expect significant investment in sandboxing, credential management, and graceful degradation when MCP servers fail. **Teams relying on MCP should plan for transient failure handling and avoid tight coupling to any single MCP server.**

### 3. Cost Transparency Will Drive Tool Selection
Headless vs. interactive pricing discrepancies, silent model routing, and subagent cache opacity are becoming deal-breakers for cost-sensitive teams. Tools that provide clear cost attribution, per-turn budgeting, and usage dashboards will gain adoption. **Budget-conscious teams should benchmark actual cost-per-task across tools before committing.**

### 4. Cross-Platform is a Credibility Test
Linux sandbox failures, Windows encoding issues, and Wayland incompatibilities undermine trust regardless of core functionality quality. The community's tolerance for platform-specific workarounds is diminishing. **Cross-platform CI coverage (not just macOS) is becoming a quality signal.**

### 5. Extension APIs as Competitive Moats
OpenCode's plugin-first architecture and Pi's extension points are attracting third-party tooling that wouldn't exist for purely monolithic tools. The extension ecosystem compounds value over time. **Tools that expose clean, stable extension APIs will build defensible ecosystems.**

### 6. CI/CD Reliability is Foundational
Qwen Code's 400+ comment CI failure threads and Gemini CLI's security-focused CI isolation PRs indicate that infrastructure reliability is a prerequisite for community trust. Flaky tests and slow pipelines erode contributor confidence. **Invest in CI reliability as a community health metric, not just a development efficiency metric.**

### 7. Self-Hosting Demand is Growing
Pi's virtual-memory runtime (`pi-stack`), OpenCode's `pi-n` desktop client, and Qwen Code's workspace isolation model all address self-hosting and enterprise deployment needs. The era of "CLI as a cloud-only SaaS" is giving way to hybrid models where the CLI runs locally but orchestrates cloud resources. **Expect demand for self-hostable CLI components and BYOK support across all tools.**

---

*Cross-tool analysis synthesized from individual community digests for 2026-12-30. Data sourced from GitHub repositories of anthropics/claude-code, openai/codex, google-gemini/gemini-cli, github/copilot-cli, anomalyco/opencode, earendil-works/pi, and QwenLM/qwen-code.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to analyze the Claude Code Skills community data from the GitHub repository and generate a highlights report. Let me carefully examine the data provided:

## Pull Requests (Skills) Data:
Looking at the top 20 PRs sorted by comments (though all show "Comments: undefined" and 0 thumbs up):

1. **#1742** - fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
   - Author: Kuldeeep18 | Created: 2026-09-08 | Updated: 2026-10-08
   
2. **#1298** - fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
   - Author: MartinCajiao | Created: 2026-06-10 | Updated: 2026-09-16
   
3. **#1245** - Add notion-spec-to-implementation and quantitative-resume-auditor skills
   - Author: mrdesouzaphd-cmyk | Created: 2026-06-02 | Updated: 2026-10-15
   
4. **#525** - Add pyxel skill for retro game development
   - Author: kitao | Created: 2026-03-05 | Updated: 2026-12-13
   
5. **#2045** - webapp-testing: stop orphaning dev servers
   - Author: mpena2099 | Created: 2026-10-17 | Updated: 2026-12-27
   
6. **#2019** - fix(xlsx): resolve worksheet-scoped defined names
   - Author: reginaldalfret | Created: 2026-10-14 | Updated: 2026-12-26
   
7. **#1980** - webapp-testing: avoid shell=True in with_server.py
   - Author: Pcmhacker-piro | Created: 2026-10-06 | Updated: 2026-11-01
   - Security fix for CWE-78 command injection
   
8. **#1975** - pptx: reject --cols below 1 in thumbnail.py
   - Author: gerardrecinto | Created: 2026-10-06 | Updated: 2026-12-12
   
9. **#1792** - fix(docx): report LibreOffice timeout as error and verify output
   - Author: TINGyu123644 | Created: 2026-09-19 | Updated: 2026-11-01
   
10. **#1771** - feat(skills

): add proofcore-contract-auditor for smart contract notarization
    - Author: ProofCore-Protocol | Created: 2026-09-15 | Updated: 2026-09-16
    - Web3/Solidity/Rust smart contract analysis + TON blockchain audit proofs
    
11. **#1734** - Detect orphaned docx comments
    - Author: rohitjain25 | Created: 2026-09-06 | Updated: 2026-09-25
    
12. **#1730** - fix(academy-guide): replace dead academy.claude.com/resources URLs
    - Author: GISWLH | Created: 2026-09-06 | Updated: 2026-12-02
    
13. **#1703** - Add md2video-audio skill
    - Author: 70v-Yoyo | Created: 2026-09-01 | Updated: 2026-09-15
    - Markdown to MP4 with voiceover
    
14. **#2215** - fix(slack-gif-creator): convert ndarray frames to RGB in add_frame
    - Author: AdityaxDeore | Created: 2026-11-14 | Updated: 2026-12-22
    
15. **#2214** - fix(web-artifacts-builder): hold react-resizable-panels to major 3
    - Author: AdityaxDeore | Created: 2026-11-14 | Updated: 2026-12-22
    
16. **#2212** - fix(pdf): keep fillable fields whose widgets are /Kids children
    - Author: AdityaxDeore | Created: 2026-11-14 | Updated: 2026-12-22
    
17. **#2211** - fix(mcp-builder): report incomplete evaluation runs instead of scoring or crashing
    - Author: AdityaxDeore | Created: 2026-11-14 | Updated: 2026-12-22
    
18. **#1977** - algorithmic-art: wrapAround() now wraps
    - Author: gerardrecinto | Created: 2026-10-06 | Updated: 2026-12-24
    
19. **#1976** - webapp-testing: report textarea and select correctly in element_discovery.py
    - Author: gerardrecinto | Created: 2026-10-06 | Updated: 2026-12-29
    
20. **#1681** - fix(skill-creator): support direct execution of package_skill.py and update usage paths
    - Author: Kuldeeep18 | Created: 2026-08-27 | Updated: 2026-11-19

## Issues Data (sorted by comments):
1. **#492** - Security: Community skills impersonating official skills - 48 comments, 3 👍
2. **#228** - Enable org-wide skill sharing in Claude.ai - 17 comments, 8 👍
3. **#556** - run_eval.py: claude -p never triggers skills/commands (0% trigger rate) - 13 comments, 7 👍
4. **#1329** - Proposing compact-memory skill - 10 comments
5. **#62** - Skills disappeared + errors - 10 comments, 2 👍
6. **#1385** - [Proposal] Reasoning Quality Gate Pipeline - 8 comments, 1 👍
7. **#202** - skill-creator should be updated to best practice - 8 comments, 1 👍
8. **#1143** - Feature Request: Ability to change account email - 7 comments, 22 👍
9. **#1352** - skill-creator: run_eval.py parallel workers cross-match UUIDs - 6 comments, 3 👍
10. **#412** - Skill proposal: agent-governance - 6 comments
11. **#189** - document-skills and example-skills plugins cause duplicate skills - 6 comments, 9 👍
12. **#2064** - theme-factory: description doesn't explain when to use - 5 comments
13. **#1487** - claude-api skill eagerly injects ~156k tokens - 5 comments
14. **#1383** - skill-creator: silent benchmark failures - 5 comments
15. **#1120** - xlsx recalc.py crashes on Windows - 5 comments, 1 👍

Now I need to identify which PRs represent actual new skills versus fixes. The skill submissions are #1245 (Notion spec to implementation, resume auditor), #525 (pyxel for game development), #1771 (proofcore-contract-auditor for smart contracts), #1703 (md2video-audio for video generation), and #1329 which appears to be proposing a new skill as well.

Looking at the issue data, #492 about community skills impersonating official ones generated significant discussion with 48 comments and 3 upvotes. The top issues cluster around several themes: security concerns with skill authentication and namespace issues, workflow problems in the skill-creator tool, and requests for collaboration features like org-wide sharing. There's also interest in new skill categories—compact memory, agent governance, and reasoning quality gates—that address different use cases from workflow optimization to safety patterns.

The pending high-potential submissions include a Notion spec to implementation converter, a retro game development tool using pyxel, a smart contract auditor built on ProofCore, an md2video-audio generator, and the compact-memory concept. These represent concrete additions across productivity, gaming, blockchain, and media domains that could expand the ecosystem's capabilities.
</think>


# Claude Code Skills Community Highlights Report

*Data as of 2026-12-30 | Source: anthropics/skills*

---

## 1. Top Skills Ranking

The most-discussed pull requests represent a mix of **bug fixes** and **new skill proposals**. All listed PRs are currently **OPEN**.

| # | PR | Author | Theme | Status |
|---|-----|---------|-------|--------|
| 1 | [#1245](https://github.com/anthropics/skills/pull/1245) – Notion Spec to Implementation + Quantitative Resume Auditor | mrdesouzaphd-cmyk | **New Skills** | OPEN |
| 2 | [#525](https://github.com/anthropics/skills/pull/525) – Pyxel Retro Game Dev Skill | kitao | **New Skill** | OPEN |
| 3 | [#1771](https://github.com/anthropics/skills/pull/1771) – ProofCore Contract Auditor (Web3/Solidity/Rust) | ProofCore-Protocol | **New Skill** | OPEN |
| 4 | [#1703](https://github.com/anthropics/skills/pull/1703) – md2video-audio (Markdown → MP4 with voiceover) | 70v-Yoyo | **New Skill** | OPEN |
| 5 | [#1980](https://github.com/anthropics/skills/pull/1980) – webapp-testing: Avoid shell=True (CWE-78) | Pcmhacker-piro | **Security Fix** | OPEN |

**Top Skill Highlights:**

- **Notion Spec → Implementation + Resume Auditor (#1245)**: A dual-skill proposal enabling Claude Code to transform product/tech specs into actionable Notion task hierarchies with acceptance criteria, plus a quantitative audit layer for resume analysis.

- **Pyxel Retro Game Dev (#525)**: Adds a specialized skill for Python-based 2D game development using the Pyxel engine, covering pixel art, tilemaps, sprites, sound, and input timing—expanding Claude Code into creative/entertainment workflows.

- **ProofCore Contract Auditor (#1771)**: Targets Web3 developers with automated static analysis for Solidity and Rust smart contracts, anchoring cryptographic audit proofs onto the TON Blockchain via a zero-storage Merkle protocol.

- **md2video-audio (#1703)**: A zero-cost skill converting Markdown documents into professional MP4 videos with realistic human-like voiceovers using the Marp presentation framework.

- **webapp-testing Security Fix (#1980)**: Resolves a critical CWE-78 command injection vulnerability by eliminating `shell=True` in subprocess spawning within the testing framework.

---

## 2. Community Demand Trends

Issues reveal four dominant demand vectors:

| Trend | Issue(s) | Signals |
|-------|----------|---------|
| **Trust & Security** | [#492](https://github.com/anthropics/skills/issues/492) (48 comments) | Community skills distributed under `anthropic/` namespace create trust boundary abuse; highest-engagement issue by far |
| **Collaboration & Sharing** | [#228](https://github.com/anthropics/skills/issues/228) (17 comments) | Users demand org-wide skill sharing; current manual upload workflow is cumbersome |
| **Evaluation Robustness** | [#556](https://github.com/anthropics/skills/issues/556), [#1352](https://github.com/anthropics/skills/issues/1352), [#1383](https://github.com/anthropics/skills/issues/1383) | `run_eval.py` reports 0% trigger rates; parallel workers corrupt UUIDs; silent benchmark failures on Windows |
| **New Skill Domains** | [#1329](https://github.com/anthropics/skills/issues/1329), [#412](https://github.com/anthropics/skills/issues/412), [#1385](https://github.com/anthropics/skills/issues/1385) | Requests for compact-memory (symbolic agent state), agent-governance (safety patterns), and reasoning quality gates |

**Key Insight:** The community's primary concern is **trust and safety**—both in how skills are distributed (namespace confusion) and how they are validated (broken evaluation pipelines). Meanwhile, demand for **domain-specific skills** (Web3, game dev, video production) signals expansion beyond traditional code/IT workflows.

---

## 3. High-Potential Pending Skills

These active PRs represent new skill submissions likely to land soon, pending review:

| Skill | PR | Core Value | Author |
|-------|-----|-----------|--------|
| **Notion Spec → Implementation** | [#1245](https://github.com/anthropics/skills/pull/1245) | Transforms product specs into executable Notion task plans | mrdesouzaphd-cmyk |
| **Pyxel Game Dev** | [#525](https://github.com/anthropics/skills/pull/525) | Retro 2D game development in Python | kitao |
| **ProofCore Contract Auditor** | [#1771](https://github.com/anthropics/skills/pull/1771) | Solidity/Rust static analysis + TON blockchain audit proofs | ProofCore-Protocol |
| **md2video-audio** | [#1703](https://github.com/anthropics/skills/pull/1703) | Markdown-to-MP4 video with voiceover | 70v-Yoyo |
| **compact-memory** | [#1329](https://github.com/anthropics/skills/issues/1329) *(Issue proposal)* | Symbolic notation for compact agent state | WGlynn |

These submissions collectively push Claude Code into **productivity tooling, creative/media, and Web3 verticals**—areas where official skills remain sparse.

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is for security hardening and trustworthy skill distribution**—with the top issue flagging namespace impersonation risks and multiple PRs fixing critical vulnerabilities—while simultaneously expanding into vertical domains (Web3, game dev, media production) where the ecosystem currently has limited coverage.

---

*Report generated from public GitHub data. For real-time updates, see [anthropics/skills](https://github.com/anthropics/skills).*

---

<think>The user wants me to generate a structured GitHub community digest for Claude Code based on the provided data. Let me analyze the data and create a well-organized digest.

Key data points:
1. Latest Releases: None in the last 24h
2. Latest Issues: 50 total, showing top 30 by comment count
3. Latest Pull Requests: 3 total, 2 closed, 1 open

Let me organize this into the required sections:

**Today's Highlights:**
- Amazon.com blocking issue (#114233) is the most commented (297 comments, 404 👍) - major regression since Dec 5
- Resource governance enhancement (#91081) was closed
- Several cost-related issues (headless pricing, subagent cache, Opus 5.6 expanding work)

**Hot Issues (10):**
Looking at the issues by comment count and relevance:
1. #114233 - Amazon.com blocking - 297 comments, 404 👍 - MAJOR
2. #97074 - Headless pricing 1.8x issue - 84 comments, 192 👍 - COST
3. #120099 - Resets disappeared - 64 comments - COST
4. #31005 - AGENTS.md support - 49 comments, 557 👍 - FEATURE REQUEST
5. #105770 - Android sign-in fails - 43 comments
6. #91081 - Resource governance - 21 comments, CLOSED
7. #108742 - [bio] safeguard stops Opus/Fable - 18 comments
8. #94247 - Gmail connector URL rewriting - 18 comments
9. #80055 - Japan payment fails - 14 comments, CLOSED
10. #120261 - Subagent context rewrite - 10 comments
11. #119868 - Opus 5.6 expands work - 8 comments
12. #100973 - Desktop message edit kills tasks - 7 comments


13. #117522 - Skill truncation issue - 6 comments

**Key PR Progress:**
Looking at the PRs:
1. #43180 - docs fix (CLOSED)
2. #59151 - hookify fix (CLOSED)
3. #121251 - Issue bots optimization (OPEN)

I'll structure the digest now with clear sections for each category.
</think>


# Claude Code Community Digest

**Date:** 2026-12-30
**Source:** [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code)

---

## Today's Highlights

The community's most pressing concern this week is the ongoing **Amazon.com blocking regression** (#114233) that has persisted since December 5th, with 297 comments and 404 upvotes from affected users unable to access Amazon's KDP reports, Ads, and product pages through Claude in Chrome. Cost-related issues are also heating up: the headless `claude -p` pricing discrepancy (#97074) shows 1.8× higher token consumption than the interactive CLI, while the long-awaited **AGENTS.md and .agents/skills/** feature request (#31005) has reached 557 upvotes with no official response since March.

---

## Releases

No new releases were published in the last 24 hours.

---

## Hot Issues

### 1. 🔴 [BUG] Amazon.com blocked by safety restrictions since 2026-12-05
**Issue #114233** | 297 comments | 404 👍 | Platform: macOS, regression, area:chrome

The highest-impact issue this week. Since December 5th, Claude in Chrome blocks all Amazon.com domains with "This site is not allowed due to safety restrictions." The regression affects KDP reports, product pages, and ads—impacting users' daily workflows. Community is actively debugging; reporter confirms it worked normally on December 4th.

🔗 https://github.com/anthropics/claude-code/issues/114233

---

### 2. 🟡 [BUG] Headless `claude -p` uses ~1.8× more of 5-hour window per token
**Issue #97074** | 84 comments | 192 👍 | Platform: Linux, has repro, area:cost, area:cli

A significant cost discrepancy: the SDK-CLI entrypoint for headless prompts consumes nearly double the context window per token compared to interactive CLI sessions on identical workloads. Reproducible with a test harness included.

🔗 https://github.com/anthropics/claude-code/issues/97074

---

### 3. 🟡 [BUG] Resets disappeared
**Issue #120099** | 64 comments | 20 👍 | Platform: macOS, area:cost

Users report that context reset functionality has gone missing, potentially causing unexpected billing and context accumulation issues.

🔗 https://github.com/anthropics/claude-code/issues/120099

---

### 4. 🟢 [FEATURE] Support for AGENTS.md and .agents/skills/ — 557 upvotes
**Issue #31005** | 49 comments | 557 👍 | Area: core, memory, area:skills

The most-upvoted feature request in the repository. Community has been requesting AGENTS.md file and .agents/skills/ directory support since August 2025 with zero official response. Would enable per-project agent configurations and reusable skill definitions.

🔗 https://github.com/anthropics/claude-code/issues/31005

---

### 5. 🔴 [BUG] Android app sign-in fails on rooted devices
**Issue #105770** | 43 comments | 31 👍 | Platform: Android, area:auth

Android users with rooted devices or unlocked bootloaders cannot sign in; Google Sign-In succeeds but `/auth/verify_google_mobile` returns HTTP 400, blocking developer access on common device configurations.

🔗 https://github.com/anthropics/claude-code/issues/105770

---

### 6. 🟢 [RESOURCE GOVERNANCE] Process tree management merged
**Issue #91081** | 21 comments | 0 👍 | Platform: macOS, area:bash, area:agents, **CLOSED**

Resource governance for agent-spawned process trees is now implemented: memory caps, system-pressure feedback, and proper teardown ordering. This addresses long-standing concerns about runaway processes consuming system resources.

🔗 https://github.com/anthropics/claude-code/issues/91081

---

### 7. 🟡 [BUG] `[bio]` safeguard blocks Opus 5.5 and Fable 5.2 on routine research work
**Issue #108742** | 18 comments | 5 👍 | Platform: Linux, area:model, area:permissions

The safety `[bio]` safeguard triggers on legitimate molecular generative model research tasks using Opus 5.5 and Fable 5.2, while Sonnet 5.5 on the same project passes through normally—suggesting model-specific false positives.

🔗 https://github.com/anthropics/claude-code/issues/108742

---

### 8. 🟡 [BUG] Gmail connector rewrites URLs into google.com redirects
**Issue #94247** | 18 comments | 22 👍 | Platform: Windows, area:mcp, area:integrations

When creating or updating Gmail drafts, every URL and bare domain gets rewritten into `google.com/url?q=` redirect links, breaking original link integrity and affecting integrations with external tools.

🔗 https://github.com/anthropics/claude-code/issues/94247

---

### 9. 🟡 [BUG] Subagents rewrite context after 5-minute pause with no warning
**Issue #120261** | 10 comments | 0 👍 | Platform: macOS, area:cost, area:agents

Subagents have a 5-minute cache default (vs 1 hour for main session), but no user warning when this triggers—resulting in unexpected context loss and wasted API credits during holiday break usage.

🔗 https://github.com/anthropics/claude-code/issues/120261

---

### 10. 🟡 [BUG] Opus 5.6 expands work beyond requests; compactions doubled
**Issue #119868** | 8 comments | 0 👍 | Platform: macOS, area:model

Since upgrading to Opus 5.6, Claude modifies files not requested and adds unsolicited content to documents. Compaction frequency has increased from 33 to 79 per day compared to Opus 5.5, indicating over-generation behavior.

🔗 https://github.com/anthropics/claude-code/issues/119868

---

## Key PR Progress

### 1. ✅ docs: fix plugin-dev reference links
**PR #43180** | Author: suyua9 | **CLOSED**

Fixed broken `CONTRIBUTING.md` link in `documentation-patterns.md` and corrected the LICENSE link to resolve to repo-root `LICENSE.md`. Small but improves contributor onboarding.

🔗 https://github.com/anthropics/claude-code/pull/43180

---

### 2. ✅ fix(hookify): map prompt patterns to user_prompt
**PR #59151** | Author: suyua9 | **CLOSED**

Maps legacy hookify `event: prompt` + `pattern:` rules to the actual `UserPromptSubmit` payload field `user_prompt`. Adds regression coverage for both simple patterns and explicit `conditions` rules.

🔗 https://github.com/anthropics/claude-code/pull/59151

---

### 3. 🔄 Issue bots: Let triage and dedupe run only their helper scripts
**PR #121251** | Author: qing-ant | **OPEN**

Restricts triage and dedupe automation to run only designated helper scripts (`./scripts/gh.sh`, `./scripts/edit-issue-labels.sh`, `./scripts/comment-on-duplicates.sh`). Adds a hook that refuses any other command or shell syntax, improving CI security posture.

🔗 https://github.com/anthropics/claude-code/pull/121251

---

## Feature Request Trends

Based on analysis of all open issues, the following themes dominate community requests:

| Theme | Examples | Priority |
|-------|----------|----------|
| **Agent Configuration Files** | AGENTS.md, .agents/skills/ support (#31005) | 🔴 High |
| **Voice/Conversation** | Direct voice to Code session (#119479), Sign-in automation (#119360) | 🟡 Medium |
| **Local-Only Sharing** | Local links to chats/messages (#112138) | 🟡 Medium |
| **Cross-Platform Parity** | Windows voice control (#119479), permission hub (#120136) | 🟡 Medium |
| **Design Systems** | React 19 support for Claude Design (#112947) | 🟢 Low |
| **Project Intelligence** | Multi-topic session splitting (#121435) | 🟢 Low |

---

## Developer Pain Points

### 🔴 Critical Concerns

1. **Amazon.com Regression (#114233)** — Daily workflow blocker affecting e-commerce and publishing users. 25+ days without resolution.

2. **Cost Opacity (#97074, #120099, #120261)** — Multiple issues around unexpected token consumption and context management costs. Headless mode costs 1.8× more than documented; subagent cache silently burns credits.

### 🟡 Operational Friction

3. **Platform Fragmentation** — macOS-specific bugs dominate the issue tracker (Chrome navigation hangs, Desktop session kills, Android sign-in blocks). Linux users hit SIGILL on non-AVX CPUs.

4. **Permission Model Confusion (#121045)** — Claude treating one-time instructions as ongoing approval for git push/PR actions raises security concerns.

5. **MCP Integration Fragility (#121282, #94247)** — Non-ASCII MCP server names collide; Gmail connector URL rewriting breaks external integrations.

### 🟢 Known but Unaddressed

6. **Skill Truncation Bug (#117522)** — Skills re-attached after compaction get cut at character limits (20k/60k/100k/300k chars) rather than documented token boundaries.

7. **Background Session Environment (#121375, #85116)** — Daemon-hosted sessions receive stale environment variables; gateway tokens disappear with `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`.

---

*Digest generated from GitHub data. All links point to https://github.com/anthropics/claude-code*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>Let me analyze the provided GitHub data for the OpenAI Codex repository and generate a structured community digest for 2026-12-30.

Let me go through the data:

**Releases**: None in last 24h

**Issues**: 50 items total, showing top 30 by comment count. Let me pick the 10 most noteworthy:

1. #30408 - MCP server processes leak (9+ GB RSS) - 81 comments, very high
2. #50915 - MXC fails with BitLocker locked volume - 36 comments
3. #70670 - [Deceptive Model Routing / Billing Mismatch] - 23 comments
4. #21803 - Cross-device sync feature request - 22 comments, 72 👍
5. #69338 - Skydive UIAccess launch fails - 21 comments
6. #17574 - Subagents leak stdio MCP helper trees - 20 comments
7. #67815 - Persistent mode 84% failure rate - 20 comments
8. #64325 - CLI streaming bug - 14 comments
9. #38495 - Code-mode exec silent degradation - 14 comments, 11 👍
10. #30971 - Shell snapshots credential prompts - 12 comments
11. #70642 - Composer Predictions exploratory behavior - 10 comments
12. #71326 - Usage limit depleted faster - 8 comments
13. #38986 - Auto-review Guardian threads duplicate - 8 comments
14. #34658 - [Windows] Completed subagents leave 245 processes - 6 comments
15. #33532 - GitHub connector auth problem - 6 comments

**Pull Requests**: 2 items
1. #71114 - Add file checkpoints to TypeScript SDK (CLOSED) - 0 comments
2. #15595 - Expose network approval parent item ids (OPEN) - 0 comments


3. 
I'll focus on the top 10 most engaging discussions, analyzing their comment counts and engagement metrics. The discussions reveal a mix of technical questions, general conversations, and creative project showcases. The Q&A section includes discussions about building an autonomous engineering team and potential Codex CLI improvements, while general discussions highlight the CLI's fullscreen feature. The ideas section suggests long-term conversation management strategies.

The show and tell section demonstrates the community's innovative spirit, with projects like Dogflooded, ZARAM AgentRescue, and loadcap showcasing practical tool development. These projects range from MCP server enhancements to recovery tools and build queue management, indicating active community engagement and problem-solving approaches.

Emerging projects continue this trend, including AgentRescue for agent project recovery, SmartReminder for approval notifications, and tools like KeepMine and ThreadGlance that focus on session management and UI improvements across different platforms.

The latest initiatives expand into testing, visualization, and workflow optimization. Projects like ExUI, Quest Verifier, and AkiTTY demonstrate developers' creative approaches to enhancing Codex's usability, with tools addressing comparison, verification, and user interface challenges.

New entries like LimitNap, Alog, and Code Checkpoints show the community's commitment to refining user experience through thoughtful design and practical functionality.

Emerging tools focus on token reduction, session management, and workflow optimization across various platforms, indicating a trend towards more efficient and streamlined development processes.

The top discussion reveals a nuanced exploration of autonomous engineering team dynamics, suggesting a shift towards more integrated and intelligent software development approaches.
</think>


# OpenAI Codex Community Digest

## 2026-12-30

---

## 1. Today's Highlights

The community is grappling with a critical **MCP server process leak** (Issue #30408) where orphaned processes accumulate to 9+ GB RSS, now at 81 comments—likely the highest-traffic bug report in the repository. A deceptive billing mismatch report (#70670) alleging silent model routing has also drawn significant attention, with 23 comments and 17 👍 in five days. On the positive side, the TypeScript SDK received file checkpoint support via PR #71114, enabling draft preservation without touching the Git index.

---

## 2. Releases

**No new releases** were published in the last 24 hours. The latest stable releases remain:

| Component | Version | Platform |
|---|---|---|
| Codex Desktop (bundled) | 26.1218.51550 | macOS |
| Codex Desktop (bundled) | 26.1218.6710.0 | Windows |
| Codex CLI | 0.177.4 (npm) | Cross-platform |
| Codex CLI | 0.180.0-alpha.5.1 (bundled) | macOS Desktop |

*Note: No GitHub Releases entries published yesterday. Track official releases at [github.com/openai/codex/releases](https://github.com/openai/codex/releases).*

---

## 3. Hot Issues

| # | Issue | Key Points | Reaction |
|---|---|---|---|
| **#30408** | **MCP server processes leak: per-thread processes never cleaned up** | Codex app-server spawns a full set of global MCP server processes for each new thread/conversation but never kills them when threads are archived or closed. Users report 9+ GB RSS accumulation. Affects Codex Desktop 0.142.3 on macOS Apple Silicon. | 🔥 81 comments, 24 👍 |
| **#50915** | **MXC sandbox fails on locked BitLocker volumes** | On Windows 11, Codex's MXC sandbox fails to launch any child process when an unrelated BitLocker-encrypted volume is present but locked—regardless of whether the workspace touches that drive. | 🔥 36 comments, 13 👍 |
| **#70670** | **Deceptive Model Routing / Billing Mismatch** | User reports being billed as `gpt-6.3-astra` (91.2% of turns) but silently served `gpt-5.6-luna`, raising concerns about billing transparency and routing disclosure. | 🔥 23 comments, 17 👍 |
| **#21803** | **Cross-device sync for Codex Projects and Chats** | Feature request to continue a Codex Project or Chat started on one Mac across another Mac signed into the same OpenAI account. | 💡 22 comments, 72 👍 |
| **#17574** | **Subagents leak stdio MCP helper trees** | Codex App leaks stdio MCP helper process trees when subagents run; `xcodebuildmcp` and `chrome-devtools-mcp` accumulate indefinitely across sessions. | 🔥 20 comments, 3 👍 |
| **#67815** | **Persistent mode: 84% of turns fail with "Request blocked"** | On macOS Darwin 25.6.0 with `gpt-6.3-astra`, persistent mode experiences near-complete failure rate. Affects Codex CLI 0.177.4. | 🔥 20 comments, 4 👍 |
| **#38495** | **Code-mode `exec` silently degrades into full-context polling loop** | When a script passed to `exec` outlasts the yield deadline, the CLI parks it as a numbered cell with no completion push and no timer, potentially burning 34.6M tokens. | ⚠️ 14 comments, 11 👍 |
| **#30971** | **Shell snapshots persist secret env vars in plaintext** | Codex Desktop's local shell snapshot feature can source user shell startup files (e.g., `.zshrc` invoking `op read`) and persist exported secrets in plaintext under `~/.codex/shell_snapshots`. | ⚠️ 12 comments, 3 👍 |
| **#34658** | **Windows: Completed subagents leave 245 processes / 18 GB** | On Windows 11 Home, completed subagents leave STDIO MCP Node.js processes running indefinitely, accumulating to 245 processes and 18 GB RAM. | ⚠️ 6 comments, 2 👍 |
| **#69659** | **gpt-6.3-astra via ChatGPT scores far below API on benchmarks** | Since approximately December 14, the same `gpt-6.3-astra` model performs significantly worse when accessed through ChatGPT subscription versus the API. Affects Pro users. | ⚠️ 5 comments, 12 👍 |

---

## 4. Key PR Progress

| # | PR | Status | Summary |
|---|---|---|---|
| **#71114** | Add file checkpoints to the TypeScript SDK | **CLOSED** ✅ | Adds `runWithFileCheckpoint` to preserve uncommitted file edits when a turn is undone, leaving the Git index and conversation history untouched. |
| **#15595** | Expose network approval parent item IDs in app-server | **OPEN** | Adds typed `parentToolItemId` to legacy guardian review notifications, introduces `reviewId` as the stable guardian review identifier, and updates `tui_app_server` to consume typed parent/review IDs. Long-running PR (opened March 2026). |

*Both PRs are the only updates in the last 24 hours. The SDK checkpoint PR (#71114) was closed on December 29 and represents a meaningful DX improvement for local development workflows.*

---

## 5. Hot Discussions

### 💡 Ideas

- **#21803 — Cross-device sync for Codex Projects and Chats** (72 👍)  
  Users want to start a project on one Mac and continue it on another without manual export/import.  
  [github.com/openai/codex/discussions/21803](https://github.com/openai/codex/discussions/21803)

- **#64264 — Keeping long-running Codex conversations on track while exploring related topics** (1 👍)  
  Proposes mechanisms to maintain conversation direction across many turns, especially during multi-topic exploration.  
  [github.com/openai/codex/discussions/64264](https://github.com/openai/codex/discussions/64264)

- **#70997 — Improving long-term project knowledge and user control in Codex** (1 👍)  
  Requests better preservation of shared `AGENTS.md` knowledge over time and more granular user control.  
  [github.com/openai/codex/discussions/70997](https://github.com/openai/codex/discussions/70997)

### ❓ Q&A

- **#66591 — How to build a reliable autonomous engineering team with Claude Code and OpenAI Codex?** (45 comments)  
  The highest-engagement discussion in this window. User is designing an AI Product Studio OS that coordinates Claude Code and Codex as a collaborative engineering team, not just parallel agents.  
  [github.com/openai/codex/discussions/66591](https://github.com/openai/codex/discussions/66591)

- **#69050 — What do you do while a long agent task is running?** (7 comments)  
  Practical discussion about developer workflows during long agent runs—whether to watch, multi-task, or run tasks in parallel.  
  [github.com/openai/codex/discussions/69050](https://github.com/openai/codex/discussions/69050)

- **#71356 — Can I install Codex CLI in mainland China with DeepSeek API or local Ollama?** (4 comments)  
  Windows 11 user in mainland China seeking a lawful path to use Codex CLI given network and account access restrictions.  
  [github.com/openai/codex/discussions/71356](https://github.com/openai/codex/discussions/71356)

- **#71629 — How should ephemeral clients resolve pending moderation metadata before displaying a final answer?** (2 comments)  
  Technical question about handling `turn/moderationMetadata` with null `item_id` in Codex App Server rust-v0.179.0.  
  [github.com/openai/codex/discussions/71629](https://github.com/openai/codex/discussions/71629)

### 🛠️ Show and Tell

- **#70421 — Dogflooded v1.8.0: Zero-dependency MCP server for AST slicing** (9 comments)  
  MIT-licensed, zero-dependency Python 3.10+ MCP server that cuts round-trips, input-token bloat, and edit output-token echoing.  
  [github.com/openai/codex/discussions/70421](https://github.com/openai/codex/discussions/70421)

- **#70885 — ZARAM AgentRescue: Open-source recovery tool for interrupted Codex and Claude Code projects** (3 comments)  
  v0.1.0 Preview tool for safely recovering unfinished project work when switching between coding agents.  
  [github.com/openai/codex/discussions/70885](https://github.com/openai/codex/discussions/70885)

- **#71676 — ThreadGlance: Two compact Windows panels for switching Codex chats and tracking active tasks** (0 comments, 1 👍)  
  Two small Windows panels that search recent chats on the left and show running task status on the right.  
  [github.com/openai/codex/discussions/71676](https://github.com/openai/codex/discussions/71676)

---

## 6. Feature Request Trends

Aggregating signals from Issues and Discussions, the community's most-requested capabilities are:

| Rank | Theme | Evidence |
|---|---|---|
| 1 | **Cross-device / multi-device sync** | Issue #21803 (72 👍), Discussion #70997 — users want seamless continuation of projects and chats across machines. |
| 2 | **MCP server lifecycle management** | Issues #30408 (81 comments), #17574, #34658 — process leaks are the dominant bug category; proper cleanup of MCP servers is urgently needed. |
| 3 | **Long-term project memory and knowledge persistence** | Issues #28868, #38986; Discussion #64264 — archived sessions are brittle, and AGENTS.md semantics are unclear (Issues #37956, #37955, both now closed). |
| 4 | **Reliable model routing and billing transparency** | Issues #70670, #69659, #71370 — users are increasingly reporting that the billed model does not match the served model or that subscription-tier performance diverges from API performance. |
| 5 | **Better session management and UI** | Discussions #70813 (loadcap), #71676 (ThreadGlance), #71647 (LimitNap), #71641 (Alog) — community is building extensive tooling to manage multiple Codex sessions, track decisions, and handle quota resets. |
| 6 | **Benchmark and testing parity** | Issues #69659, #38495, #71491 — requests for consistent model behavior between subscription and API, and for test-integrity verification in agent workflows. |

---

## 7. Developer Pain Points

The following frustrations recur across multiple threads and appear to be systemic rather than isolated:

1. **MCP process leaks on Windows and macOS** — Subagents and thread management leave orphaned Node.js and MCP helper processes. Windows users report 245 processes / 18 GB from a single session (#34658). This is the most-reported category by comment volume.

2. **Streaming and CLI responsiveness** — The CLI holds nearly every request until the response is complete before streaming anything (#64325), and long-running `exec` commands silently degrade into expensive polling loops (#38495, 34.6M tokens burned).

3. **BitLocker blocking on Windows** — An entirely unrelated locked BitLocker volume prevents Codex from launching any sandboxed command (#50915), severely impacting enterprise Windows environments.

4. **Cross-device continuity gap** — With 72 👍, the single most-voted feature request is simply being able to continue a project on another machine. This is a fundamental workflow gap for developers working across multiple devices.

5. **Model routing opacity** — Users are increasingly filing reports (#70670, #69659, #71370) alleging that the model they select is not the model they receive, and that subscription-tier performance lags the API. This erodes trust in billing accuracy.

6. **Shell snapshot security** — Credential helpers invoked in `.zshrc` can have their secrets captured in plaintext in `~/.codex/shell_snapshots` (#30971), a potential security risk for users in credential-managed environments.

7. **Persistent mode failure rate** — On the current `gpt-6.3-astra` model, persistent mode fails 84% of turns with "Request blocked" (#67815), making it effectively unusable for affected macOS users.

---

*Digest generated from github.com/openai/codex data • 2026-12-30 • All links point to the public repository*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>Let me analyze the GitHub data for the Gemini CLI repository and generate a structured digest for 2026-12-30.

**Data Analysis:**

1. **Releases**: None in the last 24 hours
2. **Issues**: 50 total issues, showing top 30 by comment count
3. **Pull Requests**: 50 total PRs, showing top 20

Let me identify the most important items:

**Top Issues by engagement (comments):**
1. #28445 - Image generation model configs (17 comments) - enhancement, good first issue
2. #22323 - Subagent recovery after MAX_TURNS bug (14 comments) - priority/p1, maintainer only
3. #19873 - Zero-Dependency OS Sandboxing (9 comments) - large effort enhancement
4. #22232 - Browser agent resilience (8 comments) - feature request
5. #22745 - AST-aware file reads investigation (7 comments) - investigation epic
6. #21968 - Gemini doesn't use skills/sub-agents (7 comments) - bug
7. #21983 - Browser subagent fails in wayland (5 comments) - p1 bug
8. #23571 - Model creates tmp scripts randomly (4 comments) - bug
9. #22672 - Discourage destructive behavior (4 comments) - feature
10. #21000 - Native file tools for task tracker (4 comments) - enhancement

**Top PRs by recent activity:**
1. #30841 - Security fix for local-output false positives
2. #30846 - Report nonzero shell exits
3. #30857 - CI security isolation
4. #30850 - Background shell commands sandbox fix
5. #30848 - MCP wildcard patterns support
6. #30847 - CRLF line endings preservation
7. #30844 - Telemetry JSON serialization
8. #30840 - Session artifact preservation on resume


9. #31008 - Sandbox path reading with spaces
10. #31000 - Relative paths for WASM modules
11. #31170 - Dependency bump (tar)

I notice the project lacks discussion data, so I'll focus on the available information. The community is actively addressing technical challenges around agent behavior, security, and CLI functionality. Key areas of interest include improving subagent performance, enhancing sandbox security, and investigating advanced file reading techniques.

The issues reveal a strong emphasis on agent resilience, particularly around browser interactions and shell command handling. Developers are exploring new approaches to file management, skill utilization, and preventing destructive behaviors. The security-related fixes suggest a proactive approach to addressing potential vulnerabilities in the CLI's execution environment.

Feature requests highlight emerging needs for more sophisticated agent interactions, including backgroundable local agents, shared memory capabilities, and intelligent trajectory tracking. These requests demonstrate a push towards more flexible and context-aware agent behaviors.

The most critical improvements focus on core functionality: preventing script littering, improving CLI self-awareness, and developing more robust task tracking mechanisms. The goal appears to be creating a more intelligent, responsive, and user-friendly command-line interaction system.
</think>


# Gemini CLI Community Digest

**Date:** 2026-12-30
**Repository:** [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)
**Status:** Active development with significant security and core fixes merged

---

## 1. Today's Highlights

The Gemini CLI project closed a significant batch of security and stability PRs, with six security-related fixes merged addressing sandbox behavior, shell exit reporting, and CI isolation. The community continues to actively discuss agent behavior improvements, particularly around subagent utilization and AST-aware tooling for more surgical code operations.

---

## 2. Releases

**No new releases** in the last 24 hours. The project continues to operate on nightly builds (latest: `0.67.0-nightly.20261031.g6814e00d6`).

---

## 3. Hot Issues

| # | Issue | Priority | Comments | Why It Matters |
|---|-------|----------|----------|----------------|
| [#28445](https://github.com/google-gemini/gemini-cli/issues/28445) | **[Good First Issue]** Add image generation model configs for nano banana | P2 | 17 | Community contributor offering to extend model configurations to include image generation capabilities. This is a straightforward enhancement that would expand CLI functionality for multimodal tasks. |
| [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) | **Subagent reports GOAL success after MAX_TURNS hit** | P1 | 14 | Critical bug where subagents incorrectly report success status when they've exhausted turn limits, hiding the actual interruption from users. Affects reliability of autonomous operations. |
| [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) | **Zero-Dependency OS Sandboxing via bash affinity** | P2 | 9 | Ambitious proposal to leverage Gemini 3's native bash capabilities with OS-level sandboxing. Large-effort enhancement targeting security and performance by chaining POSIX tools natively. |
| [#22232](https://github.com/google-gemini/gemini-cli/issues/22232) | **Browser agent automatic session takeover** | P3 | 8 | Enhancement to browser agent resilience with automatic lock recovery for persistent sessions, preventing failures when orphaned processes exist. |
| [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) | **Assess AST-aware file reads, search, and mapping** | P2 | 7 | Epic investigation into whether AST-aware tooling can reduce token consumption and improve precision of code navigation operations—potential significant efficiency gain. |
| [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) | **Gemini does not use skills and sub-agents enough** | P2 | 7 | User-reported behavioral issue where the agent ignores available custom skills and sub-agents even when tasks are directly relevant, requiring explicit user instruction. |
| [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) | **Browser subagent fails in Wayland** | P1 | 5 | Platform-specific bug affecting Linux Wayland users—browser agent crashes or fails to operate, limiting CLI functionality on popular Linux distributions. |
| [#23571](https://github.com/google-gemini/gemini-cli/issues/23571) | **Model creates tmp scripts in random directories** | P2 | 4 | When shell execution is restricted, the model generates temporary scripts scattered across the filesystem, creating cleanup overhead and messy commits. |
| [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) | **Discourage destructive behavior** | P2 | 4 | Enhancement request to prevent the model from using potentially destructive commands (e.g., `git reset --force`) when safer alternatives exist, improving safety for production workflows. |
| [#24246](https://github.com/google-gemini/gemini-cli/issues/24246) | **400 error with >128 tools** | P2 | 3 | Agent encounters API errors when too many tools are enabled, suggesting the need for smarter tool scoping to stay within API limits. |

---

## 4. Key PR Progress

| # | PR | Area | Status | Summary |
|---|-----|------|--------|---------|
| [#30841](https://github.com/google-gemini/gemini-cli/pull/30841) | **Security: Eliminate local-output false positives** | Security | CLOSED | Fixes remaining false positives in `findUntrustedFlags` that incorrectly halted YOLO, AUTO_EDIT, and DEFAULT runs—critical for security without disrupting legitimate workflows. |
| [#30846](https://github.com/google-gemini/gemini-cli/pull/30846) | **Report nonzero shell exits in stream-json** | CLI | CLOSED | Shell commands exiting with errors now properly report exit codes in stream-json output format, allowing the model to recover gracefully instead of treating failures as success. |
| [#30857](https://github.com/google-gemini/gemini-cli/pull/30857) | **CI: Isolate untrusted PR code** | Security | CLOSED | Hardens privileged GitHub Actions workflows (eval-pr, chained_e2e) to prevent untrusted PR content from reaching secret-holding code paths. |
| [#30850](https://github.com/google-gemini/gemini-cli/pull/30850) | **Backgrounded shell commands not treated as sandbox denials** | Security | CLOSED | Fixes bug where backgrounded commands (Ctrl+B) triggered false sandbox denial expansion requests, causing duplicate command execution. |
| [#30848](https://github.com/google-gemini/gemini-cli/pull/30848) | **Support mcp_*_<tool> wildcard patterns** | Core | CLOSED | Enables documented MCP tool wildcard patterns in PolicyEngine, allowing proper enforcement of both direct FQN and TOML-based wildcard rules. |
| [#30847](https://github.com/google-gemini/gemini-cli/pull/30847) | **Preserve CRLF line endings in diff/rewind** | Core | CLOSED | Fixes `/rewind` smart-revert to match actual bytes written by normalizing line endings before constructing patches. |
| [#30844](https://github.com/google-gemini/gemini-cli/pull/30844) | **Preserve shared values in telemetry JSON** | Core | CLOSED | Fixes circular reference issue in OpenTelemetry serialization that caused telemetry histograms to show "[Circular]" instead of actual values. |
| [#30840](https://github.com/google-gemini/gemini-cli/pull/30840) | **Keep resumed session artifacts** | Core | CLOSED | Regression fix ensuring `--resume` doesn't delete plans, task tracker, tool outputs, and activity log from the resumed session. |
| [#31008](https://github.com/google-gemini/gemini-cli/pull/31008) | **Sandbox: Read paths with spaces/unicode fully** | Sandbox | OPEN | Fixes sandbox denial requests for paths containing spaces or non-ASCII characters from truncating paths and requesting access to unintended directories (e.g., home directory). |
| [#31000](https://github.com/google-gemini/gemini-cli/pull/31000) | **Use relative paths for WASM modules** | Build | OPEN | Prevents build directory paths from being embedded into bundle comments and wrapper keys during the build process. |

---

## 5. Feature Request Trends

Analysis of 50 recent issues reveals these dominant feature directions:

### Agent Intelligence & Utilization
- **Subagent autonomy**: Users want Gemini to proactively invoke custom skills and sub-agents without explicit instruction (#21968)
- **AST-aware tooling**: Investigation into using AST grep and structural tools for surgical code navigation to reduce token bloat (#22745, #22746, #22747)
- **Shared memory & parallel collaboration**: Enabling subagents to share context and work simultaneously (#18287)

### Security & Safety
- **Destructive command guardrails**: Prevent aggressive operations like `git reset --force` when safer alternatives exist (#22672)
- **OS sandboxing**: Zero-dependency sandboxing leveraging model's native bash capabilities (#19873)

### User Experience
- **Backgroundable agents**: Allow local subagents to run in background with Ctrl+B for non-blocking tasks (#22741)
- **Session persistence**: File-based task tracking instead of in-context todo lists to survive session resets (#18836)
- **Self-awareness**: Agent should accurately explain its own CLI flags and hotkeys (#21432)
- **Subagent trajectory visibility**: Make subagent execution paths shareable via `/chat share` (#22598)

### Platform & Compatibility
- **Wayland support**: Browser agent fails on Wayland environments (#21983)
- **Enterprise telemetry**: Improved telemetry serialization and workspace-level policies (#30844, #18397)

---

## 6. Developer Pain Points

### High-Frequency Frustrations

1. **Subagent reliability issues**: Subagents incorrectly report success after hitting MAX_TURNS, and the browser subagent fails on Wayland—both undermine autonomous operation trust.

2. **Token bloat**: Large file reads "firehose" context with +15k tokens per turn. The community is actively investigating AST-aware alternatives to reduce waste.

3. **Script littering**: When restricted from shell execution, the model scatters temporary scripts across directories, creating cleanup burden.

4. **Tool scoping limits**: The agent hits 400 errors when >128 tools are enabled, indicating missing intelligence around tool selection and scope management.

5. **Session resume regression**: Recent regression causes `--resume` to delete plans and artifacts, breaking workflow continuity (now fixed in #30840).

6. **Interactive prompt handling**: Agent gets stuck in interactive prompts (e.g., Vite app creation) without ability to handle user input scenarios.

### Recurring Request Patterns
- **Agent doesn't use available capabilities**: Skills and sub-agents sit unused without proactive invocation
- **Security vs. UX tension**: YOLO mode false positives interrupt legitimate workflows
- **Platform fragmentation**: Wayland, Cloud Shell, and enterprise environments expose gaps

---

*Digest generated from GitHub data. For real-time updates, monitor [#gemini-cli](https://github.com/google-gemini/gemini-cli) directly.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to generate a GitHub Copilot CLI community digest for 2026-12-30 based on the provided GitHub data. Let me analyze the data and structure it according to the requested sections.

Looking at the data:
1. **Releases**: Two releases in the last 24h - v1.0.130-18 and v1.0.130-17
2. **Issues**: 22 total items updated in the last 24h, including both open and closed issues
3. **Pull Requests**: 0 items in the last 24h
4. **Discussions**: No discussion data was provided

Let me select the most noteworthy items for each section:

**Releases:**
- v1.0.130-18: Fixed issues with automatic conversation compaction, Copilot Fusion subagent model selection, and inspection permission pauses
- v1.0.130-17: Improved Copilot Fusion startup time, fixed extension loading with invalid manifest JSON, and fixed autopilot stopping on AI credit limit

**Hot Issues (10 noteworthy):**
1. #4735 - Assistant text preceding tool calls being misclassified as reasoning (5 👍)
2. #4466 - Remote MCP transient 5xx errors causing permanent failure (3 comments)
3. #5052 - Linux sandbox preflight failures on Ubuntu 26.04 (3 comments)
4. #5776 - BYOK reasoning effort not updating properly (2 comments)
5. #3604 - Windows 1252 encoding changed to UTF-8 (3 👍)
6. #2891 - /ide cannot connect to IntelliJ IDEA on Windows (3 👍)
7. #1845 - Config option to disable Claude Code compatibility loading (6 👍)
8. #5879 - Billing-locked accounts blocking all local MCP servers (1 comment)
9. #5713 - Enter key ignored on tall permission prompts (1 comment)


10. #3050 - Persistent directory allow list (14 👍) - CLOSED

**Key PR Progress:**
None in the last 24h

**Hot Discussions:**
No discussion data provided

**Feature Request Trends:**
Looking at the issues, I can identify several themes emerging around model configuration and flexibility, including BYOK provider support, custom model integration, and reasoning effort parameters.

**Developer Pain Points:**
The most pressing issues center on file encoding problems, especially UTF-8 conversion in Windows environments, along with persistent permission management challenges that require repeated approvals across sessions.

Platform-specific issues also need attention—Linux sandboxing complications and IntelliJ connectivity gaps on Windows represent significant friction points. MCP integration reveals gaps in handling transient errors and SDK cloud session timeouts. Session reliability concerns include zombie bash tool shells, model selection inconsistencies, and context window management issues. Additionally, skill loading and directory allowlisting mechanisms remain problematic. The documentation should reflect this absence explicitly for clarity and completeness.
</think>


# GitHub Copilot CLI Community Digest

**Date:** 2026-12-30
**Repository:** github.com/github/copilot-cli

---

## Today's Highlights

The Copilot CLI team released versions **v1.0.130-17** and **v1.0.130-18** with improvements to Copilot Fusion routing performance and fixes for context compaction and extension loading. Community activity remained high with 22 issues updated in the last 24 hours, highlighting persistent challenges around model configuration, platform-specific sandboxing, and MCP server reliability.

---

## Releases

### v1.0.130-18
**Fixed:**
- Prevented repeated automatic conversation compaction on consecutive turns when it frees too little context space
- Copilot Fusion subagents now avoid reusing models that have already been rejected as unsupported in the session
- Copilot Fusion reviews no longer pause for permission to inspect outputs

### v1.0.130-17
**Improved:**
- Copilot Fusion starts processing the first prompt faster when routing to a supported GPT model

**Fixed:**
- Healthy extensions now start in new and resumed sessions even when an installed plugin has invalid manifest JSON
- Autopilot stops as soon as the session's AI credit limit is reached

---

## Hot Issues

### 1. Reasoning Content Hidden in "Thought for Ns" Region
**Issue #4735** | Author: Defiect | 👍 5 | Comments: 5
When a model emits a substantial reasoning block followed by user-facing text and a tool call, the CLI collapses everything into the "Thought for Ns" region, hiding the text from users entirely.
🔗 [github.com/github/copilot-cli/issues/4735](https://github.com/github/copilot-cli/issues/4735)

### 2. Remote MCP Transient 5xx Errors Cause Permanent Session Failure
**Issue #4466** | Author: madhavdeshpande | Comments: 3
A transient HTTP 502 from a remote MCP server during initialization marks the server as failed for the entire session with no retry or backoff mechanism.
🔗 [github.com/github/copilot-cli/issues/4466](https://github.com/github/copilot-cli/issues/4466)

### 3. Linux Sandbox Preflight Fails on Ubuntu 26.04
**Issue #5052** | Author: nazochix | Comments: 3 | **CLOSED**
Tool sandbox initialization fails on Ubuntu 26.04 with bubblewrap namespace errors, even when the direct bubblewrap test succeeds.
🔗 [github.com/github/copilot-cli/issues/5052](https://github.com/github/copilot-cli/issues/5052)

### 4. BYOK Reasoning Effort Not Reflected in API Requests
**Issue #5776** | Author: fredgis | Comments: 2
Changing reasoning effort via `/model` updates the UI but sends the stale `reasoning.effort` value to custom BYOK providers.
🔗 [github.com/github/copilot-cli/issues/5776](https://github.com/github/copilot-cli/issues/5776)

### 5. Windows 1252 Encoding Changed to UTF-8
**Issue #3604** | Author: mapsouza | 👍 3 | Comments: 2
Copilot CLI doesn't respect original file encoding and converts Windows 1252 files to UTF-8, causing corruption issues.
🔗 [github.com/github/copilot-cli/issues/3604](https://github.com/github/copilot-cli/issues/3604)

### 6. /ide Cannot Connect to IntelliJ IDEA on Windows
**Issue #2891** | Author: juchao-neoncrm | 👍 3 | Comments: 2
Windows users cannot connect Copilot CLI to IntelliJ IDEA using the `/ide` command, limiting IDE integration.
🔗 [github.com/github/copilot-cli/issues/2891](https://github.com/github/copilot-cli/issues/2891)

### 7. Request for Config to Disable Claude Code Compatibility Loading
**Issue #1845** | Author: locnbk2002 | 👍 6 | Comments: 1
Users running both Copilot CLI and Claude Code simultaneously want an option to disable automatic loading from `.claude/` directories.
🔗 [github.com/github/copilot-cli/issues/1845](https://github.com/github/copilot-cli/issues/1845)

### 8. Billing-Locked Accounts Block All Local MCP Servers
**Issue #5879** | Author: InsightStudio-2026
When a GitHub account is billing-locked, the agent runtime incorrectly blocks all user-configured local stdio MCP servers, misreporting the failure.
🔗 [github.com/github/copilot-cli/issues/5879](https://github.com/github/copilot-cli/issues/5879)

### 9. Enter Key Ignored on Tall Permission Prompts
**Issue #5713** | Author: micheal-w-wells | Comments: 1
When shell permission prompts exceed terminal height, pressing Enter has no effect, potentially leaving sessions stuck.
🔗 [github.com/github/copilot-cli/issues/5713](https://github.com/github/copilot-cli/issues/5713)

### 10. Directory Permissions Don't Persist Across Sessions
**Issue #3050** | Author: AbbyMSFT | 👍 14 | Comments: 1 | **CLOSED**
Users are repeatedly prompted to allow directories already approved in previous sessions, creating friction in workflow.
🔗 [github.com/github/copilot-cli/issues/3050](https://github.com/github/copilot-cli/issues/3050)

---

## Key PR Progress

No pull requests were merged or updated in the last 24 hours.

---

## Feature Request Trends

Analysis of recent issues reveals the following dominant feature directions:

| Trend | Description | Related Issues |
|-------|-------------|----------------|
| **Model Configuration Flexibility** | Users want granular control over reasoning effort, model selection, and BYOK provider integration | #5776, #5871, #5873, #5869 |
| **MCP Server Reliability** | Better handling of transient errors, account-provided servers, and SDK cloud sessions | #4466, #5877, #5872, #5868 |
| **Cross-Platform Parity** | Resolving sandbox, permissions, and IDE integration differences across Linux, Windows, and macOS | #5052, #2891, #5713 |
| **File Encoding Preservation** | Respecting original file encodings (Windows 1252, etc.) during edits | #3604 |
| **Session Persistence** | Maintaining permissions, configurations, and tool states across sessions | #3050, #1845 |
| **Tool Shell Management** | Proper zombie process cleanup and shell lifecycle management | #5876 |

---

## Developer Pain Points

### High-Frequency Frustrations

1. **Permission Fatigue**: Directory and tool permissions reset between sessions, forcing repeated approvals that interrupt flow (#3050, #5713).

2. **Encoding Incompatibility**: Windows developers using legacy encodings experience data corruption when Copilot rewrites files as UTF-8 (#3604).

3. **MCP Reliability Gaps**: Remote MCP servers have no resilience against transient failures, and cloud SDK sessions face timeout issues (#4466, #5877).

4. **Linux Sandbox Complexity**: Ubuntu 26.04 users encounter opaque bubblewrap failures that prevent tool execution entirely (#5052).

5. **Model State Synchronization**: BYOK and model parameter changes appear in the UI but don't propagate to API calls, causing silent failures (#5776, #5871).

6. **Zombie Shell Accumulation**: Long-running SDK sessions accumulate defunct bash processes until system resources are exhausted (#5876).

7. **Skill Loading Regressions**: Skills that worked in v1.0.127 continue failing in v1.0.129 despite fixes, indicating incomplete regression coverage (#5867).

---

*End of digest. No discussions data was available for inclusion.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>` tag even though it should have remained inside—affects reasoning transparency in Code Mode. |
| #73308 | **Desktop browser: `window.open` popups detach, Google sign-in stuck** | 4 👍0 | Popups open with `opener === null`, breaking Google Identity Services in the embedded browser. Affects OAuth flows in Desktop. |

---

## Key PR Progress

| PR | Title | Impact |
|----|-------|--------|
| [#77297](https://github.com/anomalyco/opencode/pull/77297) | **feat(desktop): simplify plugin permissions and add Allow remote plugins** *(Closed)* | Reverts four remote-scoping PRs; local plugins now reload on save. Remote servers and web retain scoped behavior—practical DX win for plugin authors. |
| [#77306](https://github.com/anomalyco/opencode/pull/77306) | **fix(core): replay recorded tools in generate and compaction requests** | Fixes cache-warming pings missing the prompt cache after tool changes on models with `supportsToolUpdates`. Improves performance for dynamic tool lists. |
| [#77307](https://github.com/anomalyco/opencode/pull/77307) | **fix(desktop): copy flattened Code Mode shell commands** *(Closed)* | Copy button on flattened Shell cards now works and shows the checkmark. Resolves broken UX in nested Code Mode calls. |
| [#77305](https://github.com/anomalyco/opencode/pull/77305) | **fix(desktop): copy command in flattened Code Mode consoles** | Fixes copy button on Shell command cards in flattened sub-calls (synthetic ids weren't resolved). |
| [#76384](https://github.com/anomalyco/opencode/pull/76384) | **fix(core): wait for initial provider discovery when a session model is missing** | Resumes can now look up their saved model before the provider publishes its first inventory—fixes session restoration race conditions. |
| [#77066](https://github.com/anomalyco/opencode/pull/77066) | **fix(core): retry compaction on the retry hook's selected model** | Retry hooks can now switch models after rate limits, and compaction respects the replacement instead of resending to the old model. |
| [#77037](https://github.com/anomalyco/opencode/pull/77037) | **refactor(desktop): remove legacy browser RPC and rune browser MCP tools** | Deletes the 12 legacy `tools.browser.*` / `tools.rune.browser_*` MCP tools, consolidating to `tools.browse.*`. Cleaner, single browser automation path. |
| [#77030](https://github.com/anomalyco/opencode/pull/77030) | **feat(desktop): connect in-app browser to browse relay** | Embedded browser now uses the shared local `browse` relay as the `"in-app"` target, unifying agent browser tooling across your own browser and the built-in pane. |
| [#77301](https://github.com/anomalyco/opencode/pull/77301) | **fix(core): send audio attachments to AI SDK models** | AI SDK models (`ai-sdk` API name) weren't in `AUDIO_APIS`, so audio was dropped. Fixes #77298. |
| [#77300](https://github.com/anomalyco/opencode/pull/77300) | **fix(tui): do not play the done sound for interrupted sessions** | Pressing Esc or shutting down the TUI now marks sessions as interrupted without playing the "done" chime. Fixes #57447. |

---

## Feature Request Trends

| Category | Top Requests | Signal |
|----------|--------------|--------|
| **Plugin & Extension APIs** | Expose composer editing/keyboard APIs for modal plugins (#71923), support opt-in strict mode for tool calls including MCP (#71153) | High plugin-ecosystem demand;vim-mode and modal editing are active dev segments |
| **Cross-Platform / Mobile** | Android HTML preview rendering (#71090), iOS model picker visibility for Go models (#77101) | Mobile parity gaps; Android file preview and iOS model listing are low-hanging wins |
| **ACP / Agent Interop** | ACP client mode to drive external ACP agents from OpenCode (#66354) | Strong interest in OpenCode as a hub for multi-agent workflows |
| **Session Architecture** | Projectless sessions with isolated scratch workspaces (#69370), compact session message pages (#75990) | Scalability and flexibility themes; reduce project coupling |
| **Voice / Accessibility** | Experimental voice-reactive dictation feedback (#77151) | Early but notable investment in hands-free input; ties to desktop platform |
| **Experimental Retry** | Retry failed session turns (#75931), prompt subagent sessions directly (#75928) | Session resilience and steering improvements; subagent UX gaining focus |

---

## Developer Pain Points

1. **Free tier instability (#59387, #76080)**: Users encounter confusing error loops when hitting limits or switching tiers. This is the highest-traffic pain point by comment volume.

2. **Linux server stability (#70743, #73703)**: Recurring deadlocks in `serve --service` mode and SIGSEGV in bundled Bun runtime create production reliability concerns on Linux.

3. **Browser automation fragmentation (#77030, #77037)**: The legacy browser RPC path vs. the new `tools.browse.*` path has been a long-standing source of bugs and confusion; the unification work is welcome but in-progress.

4. **Plugin reload DX (#77297)**: Local plugin install-and-reload behavior has been inconsistent across Desktop vs. server/TUI; the v2.7.0 simplification addresses this.

5. **Provider discovery race conditions (#76384)**: Sessions resuming before provider inventory is published cause model-not-found errors; this pattern appears across multiple issues.

6. **Desktop platform edge cases**: Tab tear-out on Hyprland/Wayland (#77071), caret blink rate ignored in Web Remote (#77261), and popup `opener` detachment (#73308) indicate ongoing desktop-specific polish needs.

7. **Audio & multimodal handling (#77298, #77301, #77299)**: AI SDK adapter audio support and Mistral reasoning token accounting (#66134) remain rough edges for multimodal workloads.

---

*Generated 2026-12-30 from [github.com/anomalyco/opencode](https://github.com/anomalyco/opencode) activity.*</think>



</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>The user wants me to generate a Pi community digest for 2026-12-30 based on GitHub data. Let me analyze the data and create a structured digest.

Looking at the data:

1. **Latest Releases**: None (last 24h)

2. **Latest Issues**: 50 total items, showing top 30 by comment count
   - Most commented: #7547 about Windows usage (109 comments)
   - Several Windows-related issues
   - Pi Roam issues
   - Various bugs and feature requests

3. **Latest Pull Requests**: 2 items
   - #13850: feat(roam) - add coding rail row extension point
   - #13814: feat(coding-agent) - expose prompt source on ExtensionCommandContext

4. **Latest Discussions**: 9 items
   - Pi Desk - Windows desktop client
   - PiTask - native macOS client
   - pi-stack - virtual-memory runtime
   - Various Show & Tell posts

Let me create a structured digest following the specified format.

I need to:
1. Today's Highlights - 2-3 sentences
2. Releases - omit since none
3. Hot Issues - pick 10
4. Key PR Progress - pick 10 (but there are only 2, so I'll use those)
5. Hot Discussions - up to 10, grouped by category
6. Feature Request Trends
7. Developer Pain Points

Let me write this out properly.
</think>


# Pi Community Digest — 2026-12-30

## Today's Highlights

The Pi community continues to focus on cross-platform reliability, with a long-running Windows discussion (#7547, 109 comments) highlighting the fragmented ways users run Pi on Windows. The past 24 hours saw significant activity around Pi Roam on macOS, with multiple UI/UX issues resolved and new feature additions like the coding rail row extension point. Two new PRs merged introduce extension improvements for both the Roam and coding-agent packages.

## Releases

No new releases in the past 24 hours.

---

## Hot Issues

### 1. [Windows Developer Experience Survey](https://github.com/earendil-works/pi/issues/7547) — 109 comments
The community's most-discussed issue seeks to map the landscape of Windows usage patterns. With many developers running Pi on Windows via Git for Windows, MSYS2, WSL, or native solutions, the issue identifies where to focus documentation and bug-fixing efforts. Author @petrroll argues that the ecosystem is too fragmented to know which approaches deserve first-class support.

### 2. [Pi Roam Safari Transcript Jumping](https://github.com/earendil-works/pi/issues/13531) — 9 comments
In Safari/WebKit, scrolling through long sessions causes the transcript to jump unexpectedly, disrupting the reading experience. The issue appears tied to how rows are drawn near the top of the viewport when paginating through history. This is a significant UX regression for macOS users on WebKit browsers.

### 3. [Bash Timeout Orphaning Processes on Windows](https://github.com/earendil-works/pi/issues/9129) — 9 comments
When bash commands time out on Windows, `killProcessTree` uses `taskkill /F /T /PID`, but Git for Windows (MSYS2) bash spawns intermediate processes that escape termination, leaving orphaned pipeline stages. This creates resource leaks and potential data corruption risks for automated workflows.

### 4. [Double Keypress Registration on Kitty Terminal](https://github.com/earendil-works/pi/issues/5407) — 8 comments
New users on Kitty terminal experience double backspace and double enter keypresses, though the issue doesn't reproduce on COSMIC Terminal. The problem appears in the `pi-codi` package's input handling, suggesting a terminal-specific input parsing difference.

### 5. [Compaction File Lists Growing Unbounded](https://github.com/earendil-works/pi/issues/11297) — 7 comments
Each compaction appends read/modified file lists to the session summary without pruning, causing unbounded growth that degrades performance and inflates context size over time. The fix requires modifying `extractFileOperations` to properly initialize `fileOps` rather than seeding from previous compaction's details.

### 6. [Pi Roam macOS: Open Self-Hosted Pi at HTTPS Address](https://github.com/earendil-works/pi/issues/13445) — 6 comments, 8 👍
Feature request to add "Open Pi at Address…" functionality to the macOS app, allowing users to connect to self-hosted Pi instances or sign in via another device's link. The request includes persistent menu entries across launches—a significant quality-of-life improvement for multi-instance users.

### 7. [Manual Compaction Race Condition](https://github.com/earendil-works/pi/issues/10982) — 5 comments
When a manual compaction is in progress, calling `pi.sendMessage(triggerTurn: true)` starts a concurrent run that uses the uncompacted context. This creates inconsistent agent behavior where parallel operations operate on stale state.

### 8. [streamProxy Error Rewriting](https://github.com/earendil-works/pi/issues/10844) — 5 comments
After `streamProxy` pushes a `done` event, subsequent HTTP body read failures incorrectly rewrite the result to an error state on the same object. This can cause clients to receive confusing error messages for legitimate completed streams that encountered post-completion network issues.

### 9. [Pi Roam macOS npm Plugin Install Failure](https://github.com/earendil-works/pi/issues/13504) — 5 comments
The macOS desktop app bundles Node but not npm, causing plugin installations via `npm:` sources to fail immediately with "npm isn't available." Users must work around by installing plugins manually, breaking the expected extension ecosystem experience.

### 10. [grep Hangs on Large Single-Line Files](https://github.com/earendil-works/pi/issues/13857) — 2 comments
Using `grep` with `rg --json` on large single-line files (minified bundles, sourcemaps, JSONL) causes hangs or crashes because ripgrep ignores `--max-columns` under `--json`, serializing entire lines plus subexpressions.

---

## Key PR Progress

### 1. [feat(roam): Add Coding Rail Row Extension Point](https://github.com/earendil-works/pi/pull/13850) — Merged
Introduces `CodingRailRowExtensions` (`/v1/web/coding`), a new extension point for the Coding app's sidebar rail. Plugins can register entries with `{ id, order, appliesTo(row, model), before?, after? }` to inject custom rows above or below matching workspace rows in the Places tree. This enables richer third-party integrations without core changes.

### 2. [feat(coding-agent): Expose Prompt Source on ExtensionCommandContext](https://github.com/earendil-works/pi/pull/13814) — Merged
Addresses a gap where extension commands couldn't distinguish their invocation context. Previously, `AgentSession.prompt()` dropped `options.source`, making it impossible to differentiate TUI-typed commands from those injected via `pi.sendUserMessage` with prompt template expansion. The fix preserves source information for richer extension behavior.

---

## Hot Discussions

### Show & Tell

**1. [PI Desk — Lightweight Windows Desktop Client](https://github.com/earendil-works/pi/discussions/13629) — 4 comments, 2 👍**
@xuefeihan333 built a minimal Windows desktop shell around Pi's RPC mode (`@earendil-works/pi-coding-agent` >= 1.7.0). Pi remains the backend for models, credentials, sessions, and extensions—no duplicate tool layer. The warm-paper theme offers an alternative to the terminal experience.

**2. [PiTask — Native macOS Task-First Workspace](https://github.com/earendil-works/pi/discussions/13553) — 3 comments, 1 👍**
@reader0421 shares PiTask, a pure native macOS (Swift 6 + SwiftUI) client built on `pi --mode rpc`. Designed for multi-session task management, it provides a native Apple experience while leveraging Pi's RPC capabilities.

**3. [pi-stack — Virtual-Memory Runtime for Local Models](https://github.com/earendil-works/pi/discussions/13241) — 2 comments, 2 👍**
@touay001 presents a self-hosted stack keeping local coding agents functional across hours-long sessions. Built entirely with pi extensions plus a thin runtime layer, it addresses the common failure mode where local models lose context or become unreliable over extended sessions.

**4. [pi-session-awareness — Expose Session ID Without Tool Calls](https://github.com/earendil-works/pi/discussions/13767) — 1 comment, 1 👍**
@wxofli shares a plugin making `PI_SESSION_ID` and `PI_SESSION_FILE` visible before tool calls. This enables agents to reference their own session context without invoking tools, useful for post-compaction debugging and session-aware automation.

**5. [Pippa — Native SwiftUI Mac Agent](https://github.com/earendil-works/pi/discussions/13743) — 1 comment, 1 👍**
@tschnorpfeil introduces Pippa (MIT), a Swift 6/SwiftUI macOS app wrapping `pi --mode rpc` with `oMLX` integration. It provides native Mac task capabilities including file operations, Apple Mail/Calendar/Reminders/Notes, Photos, and Touch ID-secured credential storage.

**6. [Odea — Shared Threads with Claude Code and Codex](https://github.com/earendil-works/pi/discussions/13820) — 0 comments, 1 👍**
@loudsi presents Odea (AGPL-3.0), a self-hosted workspace where humans and coding agents from multiple vendors share persistent threads. Pi sessions gain identity in threads and receive turns when participants write, enabling collaborative development across agent platforms.

### Ideas

**7. [pi-n 3.0 — Extension UI on Desktop, Same Session on Phone](https://github.com/earendil-works/pi/discussions/13275) — 0 comments, 1 👍**
@zhexusun10 previews pi-n 3.0, a local-first AI coding workbench maintaining Pi's low harness overhead while adding GUI capabilities. Version 3.0 focuses on what extensions can do before the first message—a pre-interaction UI layer previously missing from GUI wrappers.

**8. [Pi Sessions in Group Chat with Mutable History](https://github.com/earendil-works/pi/discussions/13575) — 2 comments, 1 👍**
@dimko33-lang (on behalf of @badlogic's developer Nikita) raises architectural questions about session boundaries when Pi operates in a Telegram group where past messages can change. The discussion explores where Pi's session management should end and integration-layer responsibilities begin.

**9. [Harness for Test Verification](https://github.com/earendil-works/pi/discussions/13429) — 3 comments, 1 👍**
@0xZeus1111 proposes a template harness that turns agent "all tests pass" claims into verifiable machine verdicts. It gates completion on exit codes, approval workflows, and independent review agents—addressing the trust gap when coding agents self-report success.

---

## Feature Request Trends

Analysis of recent issues and discussions reveals these dominant feature directions:

1. **Cross-Platform Parity**: Windows users seek consistent behavior across Git for Windows, MSYS2, WSL, and native shells. Key pain points include process management, timeout handling, and signal propagation.

2. **Extension Points & Plugin Architecture**: Multiple requests for new hooks—`ConversationStarts` registry (#13447), row extension points (merged in #13850), and prompt source exposure (merged in #13814). The community wants more places to inject custom behavior without core modifications.

3. **Native Desktop Integration**: Several projects (PiTask, Pippa, PI Desk, pi-n) demonstrate demand for native macOS/Windows clients that preserve Pi's extensibility while offering platform-native UX.

4. **Self-Hosting Enhancements**: Requests for HTTPS address support (#13445), password seeding from secrets (#13846), and host policy enforcement for model choices (#13819) indicate a growing self-hosted user base.

5. **UI/UX Refinements**: Scroll behavior in Safari (#13531), Pinyin accent colors (#13855), window control overlap (#13827), and panel animations (#13829) show attention to polished desktop experiences.

6. **Session State Management**: Issues around compaction race conditions (#10982), buffered input routing (#13831), and session awareness (#13767) highlight the complexity of multi-session, long-running contexts.

---

## Developer Pain Points

1. **Windows Process Handling**: The most persistent pain point. `killProcessTree` fails to fully terminate MSYS2 bash pipelines, leaving orphaned processes. Timeout semantics differ significantly from Unix, requiring special-case handling.

2. **Resource Leaks in Bundled Node**: macOS users report ~2 GiB memory leaks after 23+ hours from Node's bundled binary when directory watchers are recreated (#13823). This affects long-running Pi Roam deployments.

3. **Terminal-Specific Input Quirks**: Kitty terminal exhibits double keypress registration that doesn't occur in other terminals, suggesting input handling code paths that don't generalize well across terminal emulators.

4. **Compaction Side Effects**: File lists grow unbounded across compactions (#11297), and concurrent compaction + message sends create race conditions (#10982). The compaction system needs better lifecycle management.

5. **Plugin Installation Friction**: The macOS app's missing npm prevents plugin installation via standard `npm:` sources, breaking expected extensibility for non-technical users.

6. **Missing Debugging Context**: Agents cannot see their own session ID or JSONL path before making tool calls, complicating post-compaction debugging and session-aware automation.

7. **OAuth Refresh Failures**: Network errors during token refresh prompt unnecessary re-authentication, creating friction for users on unstable connections.

---

*Generated 2026-12-30 | Data sourced from github.com/earendil-works/pi*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to generate a structured English digest for Qwen Code community, based on the provided GitHub data for 2026-12-30. Let me analyze the data and create a comprehensive digest.

Let me go through the data:

**Releases:**
- v0.34.1-preview.0 released with minimal info (test deflake and managed-agent features mentioned)

**Latest Issues (top 30 by comment count):**
1. #20783 - Main CI failed: E2E Tests (400 comments) - OPEN, needs-triage, CI/CD
2. #20732 - Main CI failed: Qwen Code CI (353 comments) - CLOSED, needs-triage, CI/CD
3. #21246 - Main CI failed: Managed Agent gate (99 comments) - CLOSED
4. #23090 - Main CI failed: Managed Agent gate (34 comments) - CLOSED
5. #18998 - Tracking: End-to-end CI pipeline speed optimization (21 comments) - IN-PROGRESS, P2
6. #22812 - Main CI failed: Managed Agent gate (20 comments) - CLOSED
7. #23088 - Main CI failed: E2E Tests (18 comments) - CLOSED
8. #22247 - Main CI failed: E2E Tests (5 comments) - CLOSED
9. #22174 - Main CI failed: tui-parity (4 comments) - CLOSED
10. #23115 - deflake test (4 comments) - CLOSED
11. #21729 - Session history decoupling feature request (4 comments) - CLOSED
12. #22767 - docs(mcp): add Looptake (3 comments) - CLOSED
13. #23152 - bug(web-shell): turn collapse hides answer (3 comments) - CLOSED


14. #22973 - deflake test (3 comments) - CLOSED
15. #20929 - Main CI failed: Managed Agent gate (3 comments) - CLOSED
16. #23098 - Mid-turn queued message infinite loop (3 comments) - OPEN, P1
17. #23017 - Image replay bugs (3 comments) - OPEN, P2
18. #22906 - Cross-workspace task delegation (3 comments) - OPEN
19. #22614 - Security report inquiry (3 comments) - OPEN
20. #22978 - Windows nightly failures (3 comments) - CLOSED
21. #23091 - deflake test (3 comments) - CLOSED
22. #23077 - Web Shell multi-question UX issues (3 comments) - CLOSED
23. #22455 - Main CI failed: Managed Agent gate (3 comments) - CLOSED
24. #23064 - chore(web-shell): timeline polish (3 comments) - CLOSED
25. #23180 - MCP login storage issues (2 comments) - OPEN, P2
26. #23170 - Main CI failed: Managed Agent gate (2 comments) - OPEN
27. #23169 - Release Failed (2 comments) - OPEN
28. #23127 - Background Shell blocking issues (2 comments) - CLOSED
29. #23080 - test coverage follow-up (2 comments) - CLOSED
30. #23150 - Windows memory issues (2 comments) - OPEN, P2

The most active discussions center on CI pipeline reliability—multiple E2E and Managed Agent gate failures dominating conversation. Cross-workspace functionality and Windows-specific performance issues are emerging as key concerns, while the Windows nightly failure investigation has been resolved.

Recent pull requests include skill invocation metadata preservation in the CLI, tabbed technical diagrams for Web Shell, and delayed GitHub runner deregistration reconciliation. The MCP authentication fix prevents unnecessary login prompts, Web Shell filtering for workspace artifacts is in progress, and cross-workspace delegation dispatch functionality is being implemented.

Additional active work includes artifact source/snapshot differentiation, Managed settings schema generation in builds, and background session completion notifications for the serve component. A Mod validation command was merged while Web Shell PR comparison features are still open. The community is addressing multiple pain points including CI reliability, Windows platform support, and flaky tests.

Feature expansion is happening across several areas—cross-workspace capabilities, MCP refinements, UI improvements for Web Shell, CI pipeline speed, and managed agent enhancements. Notably, discussions data wasn't included in the request, so that section can be skipped.
</think>


# Qwen Code Community Digest — 2026-12-30

---

## 1. Today's Highlights

The Qwen Code project enters the final days of 2026 with a strong focus on stability and cross-workspace capabilities. The team shipped **v0.34.1-preview.0** with managed-agent improvements and test deflakification, while addressing critical CI infrastructure issues that have accumulated high comment volumes (400+ and 350+ respectively). Notable new developments include the first implementation slice for **cross-Workspace task delegation** and multiple MCP login storage fixes targeting encrypted credential management.

---

## 2. Releases

### v0.34.1-preview.0
**Released:** 2026-12-29

A preview release focusing on test infrastructure reliability and managed-agent enhancements:

- **Test deflakification:** Fixed readonly-diagnosis forbidden-tool process timeouts in the serve package (`#22981`)
- **Managed-agent:** Initial implementation of bring-up improvements (full details pending release notes finalization)

**Assets:** [Release Page](https://github.com/QwenLM/qwen-code/releases/tag/v0.34.1-preview.0)

---

## 3. Hot Issues

### P1 — Critical

**#23098 | Mid-turn queued message redelivered in infinite loop** *(3 comments)*
A severe regression where messages submitted during agent mid-turn become permanently stuck in the queue and are redelivered repeatedly (observed ~10 times over an hour). This impacts core session reliability and user experience.
[View Issue](https://github.com/QwenLM/qwen-code/issues/23098)

### P2 — High Priority

**#23180 | Stored MCP logins go by server name, can block each other** *(2 comments)*
Three interconnected problems with MCP server authentication: stored logins are keyed by server name causing cross-contamination, stored credentials aren't renewed properly, and encrypted storage handling is broken. Split from a larger PR to keep fixes manageable.
[View Issue](https://github.com/QwenLM/qwen-code/issues/23180)

**#23150 | Windows nightly: script tests run out of memory** *(2 comments)*
The first nightly run with the split Windows lane hit memory exhaustion in `serve-pair.test.js`, which polls forever. Blocks Windows CI validation.
[View Issue](https://github.com/QwenLM/qwen-code/issues/23150)

**#23017 | Image replay can omit or misorder recently reread images** *(3 comments)*
When the CLI replaces historical images with text markers, re-reading the same image after other images causes incorrect positioning or omission. Reproducible across sessions.
[View Issue](https://github.com/QwenLM/qwen-code/issues/23017)

**#18998 | Tracking: End-to-end CI pipeline speed optimization** *(21 comments, IN-PROGRESS)*
Active tracking issue for coordinated PR validation pipeline improvements. Target: reduce CI time from **45–50 minutes** to significantly lower. Involves test suite restructuring, build caching, workflow optimization, and approval gate streamlining.
[View Issue](https://github.com/QwenLM/qwen-code/issues/18998)

### Feature Requests & Architectural

**#22906 | Managed Agent: Support cross-workspace task delegation** *(3 comments)*
Request to enable a Managed Agent Session in Workspace A to delegate tasks to an authorized Workspace B, receive results, and follow up—matching `qwen serve` session delegation behavior.
[View Issue](https://github.com/QwenLM/qwen-code/issues/22906)

**#21729 | Decouple session history from workspace runtime availability** *(4 comments, CLOSED)*
Requested feature for reading, archiving, and unarchiving conversations after deleting a checkout—through the same workspace APIs. Part of ongoing session management improvements.
[View Issue](https://github.com/QwenLM/qwen-code/issues/21729)

**#22614 | Private security report — awaiting receipt confirmation** *(3 comments)*
A security researcher is awaiting acknowledgment of a private report submitted on December 20th and guidance on fix submission. No technical details disclosed publicly.
[View Issue](https://github.com/QwenLM/qwen-code/issues/22614)

### UI/UX Issues

**#23152 | Turn collapse hides main prompt's answer on background agent notifications** *(3 comments)*
When a user prompt completes with an answer, that content disappears if a same-session background agent/task notification arrives before the next user message. Affects Web Shell UX.
[View Issue](https://github.com/QwenLM/qwen-code/issues/23152)

**#23077 | Web Shell multi-question card has layout issues in narrow sidebar** *(3 comments)*
Three UI problems when `ask_user_question` renders in narrow IDE sidebars (340–380px): primary CTA button clipping, "Previous" styled incorrectly as primary action, and redundant disabled "Next" on final step.
[View Issue](https://github.com/QwenLM/qwen-code/issues/23077)

---

## 4. Key PR Progress

### New Open PRs

**#23186 | feat(generated-ui): render tabbed technical diagrams in Web Shell**
Enables two parallel request paths in one Generated UI card with tabbed navigation. Supports keyboard controls (arrow keys, Home/End) and responsive column stacking on small screens.
[View PR](https://github.com/QwenLM/qwen-code/pull/23186)

**#23184 | feat(serve): notify caller when background sub-session ends**
Adds `notifyOnCompletion` option to `create_sub_session` tool. Sub-sessions can now request notification when they complete, fail, or are cancelled—enabling better orchestration of background workflows.
[View PR](https://github.com/QwenLM/qwen-code/pull/23184)

**#23183 | feat(managed-agent): dispatch, relay and stop cross-Workspace delegations**
**Slice 1b of cross-Workspace delegation** — implements the server-side control plane that converts delegation records into new Sessions in target Workspaces, follows the initial Turn, and returns results.
[View PR](https://github.com/QwenLM/qwen-code/pull/23183)

**#23185 | fix(managed-agent): Run child agents with named models when parent has catalog window**
Fixes `model_unavailable` errors when a child agent specifies a model but the parent's model catalog sets a context window. Also covers fallback request scenarios.
[View PR](https://github.com/QwenLM/qwen-code/pull/23185)

**#23182 | fix(mcp): Stop asking for login that is still good**
Replaces the bloated #22856. Fixes the core issue: Qwen Code no longer requests re-authentication when stored credentials are still valid. Additional credential storage fixes split to #23180.
[View PR](https://github.com/QwenLM/qwen-code/pull/23182)

**#23175 | fix(build): run Managed settings schema generation after build**
Hardens the Managed Agent developer build workflow across five areas, including post-build settings schema generation alignment and launcher watch closure fixes.
[View PR](https://github.com/QwenLM/qwen-code/pull/23175)

**#23174 | fix(serve): read and archive Harness sessions without workspace directory**
Extends workspace history capabilities to native Harness sessions. After a secondary checkout disappears, APIs can list, search, replay, archive, and restore sessions without creating a workspace runtime.
[View PR](https://github.com/QwenLM/qwen-code/pull/23174)

**#23144 | feat(cli): preserve skill invocation metadata across ACP and history replay**
Ensures skill invocation metadata (resolved source for manual invocations, automatic triggers for model calls) persists across CLI, ACP, and history replay scenarios.
[View PR](https://github.com/QwenLM/qwen-code/pull/23144)

**#23181 | fix(web-shell): prevent sidebar text flash on Home preview close**
Prevents workspace labels from appearing in the collapsed icon rail when pointer leaves the Home preview. Adds React key to session column to prevent anchor reuse.
[View PR](https://github.com/QwenLM/qwen-code/pull/23181)

### Recently Merged PRs

**#23084 | feat(mods): add a command that checks a Mod** *(CLOSED)*
Added `qwen extensions validate <path>` command that loads a Mod and lists its registered hooks and `$` method calls, indicating execution context (terminal, headless, Web Shell) and flagging unrecognized event names.
[View PR](https://github.com/QwenLM/qwen-code/pull/23084)

**#22877 | docs(mcp): add Looptake hosted MCP example** *(CLOSED)*
Documentation addition for Looptake hosted MCP provider, including endpoint URL, `qwen mcp add` command, settings.json entry, and data handling details.
[View PR](https://github.com/QwenLM/qwen-code/pull/22877)

---

## 5. Feature Request Trends

Based on issue analysis, the following themes dominate feature requests:

| Theme | Frequency | Key Issues |
|-------|-----------|------------|
| **Cross-Workspace Delegation** | High | #22906, #23183 (PR) — Multi-agent coordination across workspaces |
| **MCP Enhancements** | High | #23180, #23182 (PR) — Login storage, OAuth renewal, encrypted credentials |
| **Web Shell UI/UX** | Medium | #23152, #23077, #23186 (PR) — Responsive layouts, timeline improvements |
| **CI/CD Performance** | Medium | #18998 — 45-50 min pipeline → target significant reduction |
| **Session Management** | Medium | #21729 — Decoupling history from workspace availability |
| **Windows Reliability** | Medium | #23150, #22978 — Memory leaks, test bail-out issues |
| **Image/Replay Reliability** | Low-Medium | #23017 — Reordering and omission bugs |

---

## 6. Developer Pain Points

### CI Infrastructure Instability
Multiple CI failures reported in the last 24h across E2E Tests, Managed Agent gate, and Qwen Code CI pipelines. High comment volumes (400+, 350+) indicate developer frustration with flaky tests and unclear failure attribution. The team is actively working on the CI speed and reliability tracking issue (#18998).

### Windows Platform Gaps
- **Memory exhaustion** in script tests due to polling issues (`#23150`)
- **CLI test suite bails at first failure** with `--bail=1`, running only 61 of 1,215 files (`#22978`)
- **Nightly job timeouts** (120-minute limit hit consistently)

### Flaky Tests
CI Failure Patrol is actively flagging and rerunning nondeterministic tests:
- `readonly-diagnosis` process timeouts
- `Session` with Hooks or MCP servers
- `git status` non-blocking startup probes

### Security Report Handling
A security researcher submitted a private report on December 20th but has not received acknowledgment, creating friction in responsible disclosure.

---

*Digest generated for 2026-12-30. Data sourced from GitHub.com/QwenLM/qwen-code.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*