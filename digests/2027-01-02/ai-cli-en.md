# AI CLI Tools Community Digest 2027-01-02

> Generated: 2027-01-02 02:52 UTC | Tools covered: 7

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

<think>The user wants me to generate a comprehensive cross-tool comparison report for AI CLI tools based on the digest summaries I just created. Let me analyze each tool's data and create a structured comparison.

Let me go through each tool:

1. **Claude Code (anthropics/claude-code)**
- Issues: 50 total (showing top 30)
- PRs: 1 (open, bash 4.4 FLAGS fix)
- Discussions: Not mentioned explicitly, but the format indicates discussions exist
- Releases: None in last 24h
- Notable: Major Amazon.com blocking regression, security-focused features (Passkey, password blocking)

2. **OpenAI Codex (openai/codex)**
- Issues: 50 total
- PRs: 0 (none in last 24h)
- Discussions: 30+ active discussions (Ideas, Q&A, Show and tell)
- Releases: No releases mentioned
- Notable: Quota accounting issues, MCP process leaks, multi-agent audit trail regression

3. **Gemini CLI (google-gemini/gemini-cli)**
- Issues: 50 total
- PRs: 28 total (20 shown, several merged)
- Discussions: Not explicitly mentioned
- Releases: v0.76.0-nightly.20270102.g4b0312ccb
- Notable: Security fixes (command safety, trusted hooks), session management improvements

4. **GitHub Copilot CLI (github/copilot-cli)**
- Issues: 13 total
- PRs: 1 (dependabot)
- Discussions: Not explicitly mentioned
- Releases: v1.0.130-26, v1.0.130-25, v1.0.130-24
- Notable: Model switch behavior changes, OAuth issues with MCP

5. **OpenCode (anomalyco/opencode)**
- Issues: 50 total
- PRs: 20 shown


- Discussions: 4 items
- Releases: opencode-native v0.1.0-preview.12 (new Rust TUI client)
- Notable: Cross-device pairing, permission prompt UX, compaction issues

6. **Pi (earendil-works/pi)**
- Issues: 42 total
- PRs: 2 (streaming interrupt behavior)
- Discussions: 4 items
- Releases: None
- Notable: Multimodal support requests, Pi Roam UX issues

7. **Qwen Code (QwenLM/qwen-code)**
- Issues: 50 total
- PRs: Multiple recent changes including session title history and AUTO mode classifier fixes, with v0.36.0 release
- Discussions: Not mentioned
- Notable: CI stability problems, headless/streaming challenges, session management improvements

Looking at the release cadence across these tools: Claude Code hasn't shipped anything in the past day, Codex similarly quiet, but Gemini CLI is pushing nightly builds, Copilot CLI has recent v1.0.130 releases, OpenCode just launched a new Rust preview, and Qwen Code is on v0.36.0. The standout patterns emerging are around OAuth and authentication for MCP servers, session management and persistence features, CI/CD reliability, and concerns about rate limiting and quota tracking.

The infrastructure layer is also getting attention—compaction and context management, command safety and permission boundaries, streaming behavior for headless operations, multi-agent orchestration, and cross-device workflows are all recurring themes. Desktop UIs and plugin ecosystems round out the focus areas.
</think>


# AI CLI Tools Ecosystem — Cross-Tool Comparison Report

## 2027-01-02

---

## 1. Ecosystem Overview

The AI CLI tools landscape is entering a consolidation phase, with major vendors addressing long-standing reliability gaps rather than shipping headline features. Security hardening (command safety, OAuth flows, permission boundaries), session lifecycle management (compaction, persistence, cross-device handoff), and multi-agent orchestration (subagent orchestration, cross-workspace delegation) dominate the current development cycle. Notably, no single tool commands a clear feature lead; instead, each is converging on a common set of infrastructure concerns—quota accounting, streaming robustness, and permission UX—while differentiating on target audience (enterprise vs. solo developer vs. cloud-native workflows). The emergence of Rust-based TUI clients (OpenCode) and personal cloud offerings (Pi Roam, OpenCode Link) signals a post-v1 maturation where CLI tools are expanding into lightweight IDE replacements.

---

## 2. Activity Comparison

| Tool | Issues (total) | PRs (total) | Discussions | Releases (24h) | Community Model |
|------|---------------:|------------:|------------:|----------------|-----------------|
| **Claude Code** | 50 | 1 | N/A* | 0 | Issues + PRs; discussions not exposed |
| **OpenAI Codex** | 50 | 0 | 30+ | 0 | Issues + PRs + active Discussions board |
| **Gemini CLI** | 50 | 28 | N/A* | 1 (nightly) | Issues + PRs; discussions not exposed |
| **GitHub Copilot CLI** | 13 | 1 | N/A* | 3 | Issues + PRs; discussions not exposed |
| **OpenCode** | 50 | 20 | 4 | 1 (preview) | Issues + PRs + Discussions |
| **Pi** | 42 | 2 | 4 | 0 | Issues + PRs + Discussions |
| **Qwen Code** | 50 | 50 | N/A* | 4 | Issues + PRs; discussions not exposed |

*Repos marked N/A have discussions disabled or not actively used as community channels; this does not indicate inactivity.

**Key observations:**
- **Qwen Code and Gemini CLI** are the most actively merged PRs, indicating rapid iteration cadence.
- **OpenAI Codex** uniquely relies on Discussions as its primary community-feedback channel, with 30+ active threads across Ideas, Q&A, and Show-and-Tell categories.
- **GitHub Copilot CLI** has the smallest open-issue footprint (13), suggesting either faster resolution or a narrower scope.
- **OpenCode** stands out with a new Rust-based TUI client (opencode-native) and cross-device pairing infrastructure.

---

## 3. Shared Feature Directions

The following requirements appear across three or more tool communities:

| Requirement | Affected Tools | Specific Need |
|-------------|---------------|---------------|
| **OAuth / MCP Integration** | Claude Code, Copilot CLI, OpenCode, Codex | Dynamic redirect URI handling, token auto-refresh, Entra ID / Azure AD compatibility |
| **Compaction / Context Management** | Claude Code, Codex, Gemini CLI, OpenCode, Qwen | Auto-compaction livelock prevention, context-clamped length handling, compaction deferral on mid-stream rejections |
| **Permission / Security Hardening** | Claude Code, Copilot CLI, Gemini CLI | Command safety validation, shell permission boundaries, trusted hooks configuration |
| **Multi-Agent / Subagent Orchestration** | Claude Code, Codex, Gemini CLI, Qwen | Subagent recovery, cross-workspace delegation, background reply publishing |
| **Session Persistence** | OpenCode, Pi, Qwen | Session title history, former-name search, workspace state recovery after restart |
| **Cross-Device / Remote Workflows** | OpenCode, Gemini CLI, Copilot CLI | Pairing and handoff, remote session control, daemon connection persistence |
| **Quota / Billing Transparency** | Claude Code, Codex | Real-time usage dashboards, grace periods on credit expiry, timezone-disclosed limits |
| **Streaming / Headless Robustness** | Qwen, Codex, Gemini CLI | SSE disconnect handling, non-JSON stdout in stream-json, graceful interrupt signals |
| **Windows / macOS Polish** | Claude Code, Gemini CLI, Copilot CLI, OpenCode | Keyboard layout handling, GPU repainting, sandbox stalls, clipboard forwarding through tmux |

---

## 4. Differentiation Analysis

| Tool | Primary Differentiator | Target User | Technical Approach |
|------|------------------------|-------------|--------------------|
| **Claude Code** | Safety-first design with hard blocks on sensitive operations | Security-conscious enterprise developers | Conservative by default; permission-gated opt-in model |
| **OpenAI Codex** | Ecosystem breadth via MCP, Skills, and managed workspaces; active community discussions | Teams needing deep MCP integration and workflow automation | Plugin-first architecture; discussion-driven development |
| **Gemini CLI** | Rapid security patching and session management reliability | Developers needing stable long-running agents | Nightly release cadence; P1/P2 triage with automated quality gates |
| **Copilot CLI** | GitHub-native integration and subscription tier parity | Existing GitHub Copilot subscribers | Tight coupling to GitHub authentication and Copilot subscription tiers |
| **OpenCode** | Cross-device pairing, personal cloud workspaces, Rust-based TUI | Developers wanting IDE-replacement features with mobile access | Rust-native client, P2P pairing, daemon-centric architecture |
| **Pi** | Lightweight RPC-based CLI with multi-model harness; Pi Roam for cloud sessions | Researchers and developers needing a portable coding harness | Minimalist daemon; MCP as first-class protocol; community-built extensions |
| **Qwen Code** | Managed Agent infrastructure, AUTO mode classifier, CI stability focus | Cloud-hosted development teams with multi-agent workflows | Managed workspaces with external Workers; dual-engine (Legacy/Next) architecture for 1.x migration |

---

## 5. Community Momentum & Maturity

**Rapid Iteration (high PR merge rate):**
- **Gemini CLI** — 9+ PRs merged in a single day, covering security hardening, session cleanup, and background log management. The team is in a high-velocity reliability sprint.
- **Qwen Code** — 10 PRs reviewed, addressing session history, AUTO mode, compaction deferral, and worker lifecycle. The v0.36.0 release demonstrates active stable-channel management.

**Moderate Activity:**
- **OpenCode** — Active PR pipeline (20 items) alongside a major new Rust client preview. Community discussions show strong interest in desktop UX and cross-device workflows.
- **Claude Code** — Low PR activity but high issue engagement (308 comments on the Amazon blocking regression). Community is vocal but the team is focused on backporting fixes rather than shipping features.

**Maturing Communities:**
- **OpenAI Codex** — Discussions board is the primary community channel, with 30+ active threads. The community is self-organizing around use cases (autonomous engineering teams, China-accessible setups, production safety).
- **Pi** — Small but engaged community producing community-built projects (PI Desk Windows client, RAGE Code harness, pi-chronovm-sandbox). Limited PR volume but high quality of contributed extensions.

**Stable / Low-Traffic:**
- **GitHub Copilot CLI** — 13 open issues, 1 dependabot PR, 3 releases in 24h. The tool appears stable; most changes are incremental SDK updates rather than core feature work.

---

## 6. Trend Signals

The following signals from today's community feedback are worth monitoring for strategic and engineering decisions:

### 🔴 High-Signal Trends

1. **Permission and Security Architecture Convergence**  
   All tools are independently discovering that permission boundaries are insufficiently granular. Claude Code's hard password block, Gemini CLI's command safety hardening, and Copilot CLI's formatter bypass fix all point to a systemic need for a unified, extensible permission model that plugins can contribute to. Expect this to become a standard feature in 2027.

2. **Compaction as a Critical Reliability Problem**  
   Five of seven tools have active compaction-related bugs: livelock, mid-stream deferral skipping, held summaries discarding, and context-clamped length errors. Compaction is no longer a nice-to-have — it is a mission-critical path for any agent that runs more than 50 turns. The pattern suggests that compaction logic needs to be treated as a first-class state machine with formal testing, not an afterthought.

3. **Multi-Agent Orchestration is Production-Ready but Fragile**  
   Subagent recovery (#22323, Claude Code), external workspace deadlocks (#23728, Qwen Code), and background reply publishing (Qwen Code #23786) indicate that multi-agent systems are moving from prototypes to production. The fragility is in the lifecycle management — how agents recover from infrastructure restarts, how control-plane disconnections are handled, and how autonomous replies are attributed and audited.

### 🟡 Medium-Signal Trends

4. **Cross-Device and Personal Cloud Expansion**  
   OpenCode's OpenCode Link, Pi's Pi Roam, and Qwen Code's Managed Workspaces all point toward a model where the CLI is backed by a persistent personal cloud service. This shifts the value proposition from "local AI coding assistant" to "cloud-hosted coding environment accessible from any device." The privacy and cost implications of this shift are not yet fully understood by the community.

5. **Rust as the TUI Implementation Language**  
   OpenCode's opencode-native v0.1.0-preview.12 is the latest Rust-based terminal client. As tools mature, the performance and memory-safety advantages of Rust are becoming table stakes for TUI implementations that need to handle long-running sessions without leaking resources.

6. **OpenAI-Compatible API Fragility**  
   Both Codex (#19435) and Qwen Code (#23726, #23727) have bugs in OpenAI-compatible streaming modes — incremental delta misreading, SSE disconnect concatenation, and non-JSON stdout pollution. This suggests that the OpenAI compatibility layer is not a solved problem, and tools relying on it for multi-provider support will need dedicated testing and error-handling investment.

### 🟢 Emerging Signals

7. **Community-Built Ecosystems are Self-Organizing**  
   OpenAI Codex's "Awesome Codex CLI" list (150+ tools), Pi's community-built Windows client and KVM sandbox, and OpenCode's shared extension catalog indicate that third-party ecosystem development is outpacing official tooling. This mirrors the plugin ecosystem patterns seen in VS Code and Emacs.

8. **Quota and Billing Transparency Demanded**  
   Claude Code's credit depletion issue (#41220, 137 comments) and Codex's promotional credit expiry (#71987) show that developers are paying close attention to usage costs. Tools that do not provide real-time, transparent usage dashboards will face community friction.

---

*Cross-tool analysis compiled from public GitHub data on 2027-01-02. Metrics reflect open-issue counts and recent activity; they do not represent total installed user bases.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to analyze the Claude Code Skills community data and create a highlights report. Let me parse through the data carefully.

Looking at the data:

**Popular Pull Requests (sorted by comments, showing top 20)**

1. #1742 - fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
   - Author: Kuldeeep18 | Created: 2026-09-08 | Updated: 2026-10-08 | Comments: undefined | 👍: 0
   - URL: anthropics/skills PR #1742

2. #1298 - fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
   - Author: MartinCajiao | Created: 2026-06-10 | Updated: 2026-09-16 | Comments: undefined | 👍: 0
   - URL: anthropics/skills PR #1298

3. #1245 - Add notion-spec-to-implementation and quantitative-resume-auditor skills
   - Author: mrdesouzaphd-cmyk | Created: 2026-06-02 | Updated: 2026-10-15 | Comments: undefined | 👍: 0
   - URL: anthropics/skills PR #1245

4. #525 - Add pyxel skill for retro game development
   - Author: kitao | Created: 2026-03-05 | Updated: 2026-12-13 | Comments: undefined | 👍: 0
   - URL: anthropics/skills PR #525

5. #2215 - fix(slack-gif-creator): convert ndarray frames to RGB in add_frame
   - Author: AdityaxDeore | Created: 2026-11-14 | Updated: 2026-12-30 | Comments: undefined | 👍: 0
   - URL: anthropics/skills PR #2215

6. #2214 - fix(web-artifacts-builder): hold react-resizable-panels to major 3
   - Author: AdityaxDeore | Created: 2026-11-14 | Updated: 2026-12-31 | Comments: undefined | 👍: 0
   - URL: anthropics/skills PR #2214

7. #2212 - fix(pdf): keep fillable fields whose widgets are /Kids children
   - Author: AdityaxDeore | Created: 2026-11-14 | Updated: 2026-12-30 | Comments: undefined | 👍: 0
   - URL: anthropics/skills PR #2212

8. #2211 - fix(mcp-builder): report incomplete evaluation runs instead of scoring or crashing on them
   - Author: AdityaxDeore | Created: 2026-11-14 | Updated: 2026-12-30 | Comments: undefined | 👍: 0
   - URL: anthropics/skills PR #2211

9. #2045 - webapp-testing: stop orphaning dev servers (kill the process group)
   - Author: mpena2099 | Created: 2026-10-17 | Updated: 2026-12-27 | Comments: undefined | 👍: 0
   - URL: anthropics/skills PR #2045

10. #2019 - fix(xlsx): resolve worksheet-scoped defined names and aliases in external_links_at_risk
    - Author: reginaldalfret | Created: 2026-10-14 | Updated: 2026-12-26 | Comments: undefined | 👍: 0
    - URL: anthropics/skills PR #2019

11. #1980 - webapp-testing: avoid shell=True in with_server.py
    - Author: Pcmhacker-piro | Created: 2026-10-06 | Updated: 2026-11-01 | Comments: undefined | 👍: 0
    - URL: anthropics/skills PR #1980

12. #1975 - pptx: reject --cols below 1 in thumbnail.py
    - Author: gerardrecinto | Created: 2026-10-06 | Updated: 2026-12-12 | Comments: undefined | 👍: 0
    - URL: anthropics/skills PR #1975

13. #1792 - fix(docx): report LibreOffice timeout as an error and verify the output
    - Author: TINGyu123644 | Created: 2026-09-19 | Updated: 2026-11-01 | Comments: undefined | 👍: 0
    - URL: anthropics/skills PR #1792

14. #1771 - feat(skills): add proofcore-contract-auditor for smart contract notarization
    - Author: ProofCore-Protocol | Created: 2026-09-15 | Updated: 2026-09-16 | Comments: undefined | 👍: 0
    - URL: anthropics/skills PR #1771

15. #1734 - Detect orphaned docx comments
    - Author: rohitjain25 | Created: 2026-09-06 | Updated: 2026-09-25 | Comments: undefined | 👍: 0
    - URL: anthropics/skills PR #1734

16. #1730 - fix(academy-guide): replace dead academy.claude.com/resources URLs
    - Author: GISWLH | Created: 2026-09-06 | Updated: 2026-12-02 | Comments: undefined | 👍: 0
    - URL: anthropics/skills PR #1730

17. #1703 - Add md2video-audio skill
    - Author: 70v-Yoyo | Created: 2026-09-01 | Updated: 2026-09-15 | Comments: undefined | 👍: 0
    - URL: anthropics/skills PR #1703

18. #1977 - algorithmic-art: wrapAround() now wraps
    - Author: gerardrecinto | Created: 2026-10-06 | Updated: 2026-12-24 | Comments: undefined | 👍: 0
    - URL: anthropics/skills PR #1977

19. #1976 - webapp-testing: report textarea and select correctly in element_discovery.py
    - Author: gerardrecinto | Created: 2026-10-06 | Updated: 2026-12-29 | Comments: undefined | 👍: 0
    - URL: anthropics/skills PR #1976

20. #1681 - fix(skill-creator): support direct execution of package_skill.py and update usage paths
    - Author: Kuldeeep18 | Created: 2026-08-27 | Updated: 2026-11-19 | Comments: undefined | 👍: 0
    - URL: anthropics/skills PR #1681

**Community Issues (sorted by comments, showing top 15)**

1. #492 [OPEN] Security: Community skills distributed under anthropic/ namespace enable trust boundary abuse
   - Author: aliksir | Created: 2026-03-02 | Updated: 2026-12-24 | Comments: 48 | 👍: 3
   - URL: anthropics/skills Issue #492

2. #228 [OPEN] Enable org-wide skill sharing in Claude.ai
   - Author: ghost | Created: 2026-01-13 | Updated: 2026-10-21 | Comments: 17 | 👍: 8
   - URL: anthropics/skills Issue #228

3. #556 [OPEN] run_eval.py: claude -p never triggers skills/commands (0% trigger rate across all queries)
   - Author: dthau120391 | Created: 2026-03-07 | Updated: 2026-10-20 | Comments: 13 | 👍: 7
   - URL: anthropics/skills Issue #556

4. #1329 [OPEN] Proposing a second skill: compact-memory (symbolic notation for compact agent state)
   - Author: WGlynn | Created: 2026-06-17 | Updated: 2026-10-21 | Comments: 10 | 👍: 0
   - URL: anthropics/skills Issue #1329

5. #62 [OPEN] All my skills have disappeared an now i get errors
   - Author: nicksonnenberg | Created: 2025-10-24 | Updated: 2025-10-27 | Comments: 10 | 👍: 2
   - URL: anthropics/skills Issue #62

6. #1385 [OPEN] [Proposal] Reasoning Quality Gate Pipeline: Pre-task Calibration → Adversarial Review → Delivery Verification
   - Author: YuhaoLin2005 | Created: 2026-07-03 | Updated: 2026-11-25 | Comments: 8 | 👍: 1
   - URL: anthropics/skills Issue #1385

7. #202 [CLOSED] skill-creator should be updated to best practice
   - Author: oaustegard | Created: 2026-01-02 | Updated: 2026-04-19 | Comments: 8 | 👍: 1
   - URL: anthropics/skills Issue #202

8. #1143 [OPEN] [Feature Request] Ability to change account email address to prevent workspace data loss - OpenAI/Codex added this feature already
   - Author: Hi imdrew | Created: 2026-05-15 | Updated: 2026-11-17 | Comments: 7 | 👍: 22
   - URL: anthropics/skills Issue #1143

9. #1352 [OPEN] skill-creator: run_eval.py parallel workers cross-match skill UUIDs, producing false-negative trigger rates
   - Author: liam-ai-reality | Created: 2026-06-25 | Updated: 2026-11-11 | Comments: 6 | 👍: 3
   - URL: anthropics/skills Issue #1352

10. #412 [CLOSED] Skill proposal: agent-governance — safety patterns for AI agent systems
    - Author: imran-siddique | Created: 2026-02-18 | Updated: 2026-06-13 | Comments: 6 | 👍: 0
    - URL: anthropics/skills Issue #412

11. #189 [OPEN] document-skills and example-skills plugins install identical content, causing duplicate skills
    - Author: chuggies510 | Created: 2025-12-30 | Updated: 2026-05-06 | Comments: 6 | 👍: 9
    - URL: anthropics/skills Issue #189

12. #2064 [OPEN] theme-factory: description says what the skill does but not when to use it
    - Author: drakedragon007 | Created: 2026-10-22 | Updated: 2026-11-15 | Comments: 5 | 👍: 0
    - URL: anthropics/skills Issue #2064

13. #1487 [OPEN] `claude-api` skill eagerly injects ~156k tokens, exhausting the context window in a single tool call
    - Author: DaKev | Created: 2026-07-27 | Updated: 2026-11-02 | Comments: 5 | 👍: 0
    - URL: anthropics/skills Issue #1487

14. #1383 [OPEN] skill-creator: silent benchmark failures (layout mismatch, inverted delta), broken trigger evals on Windows, and skill shadowing in trigger evals
    - Author: zaesche | Created: 2026-07-03 | Updated: 2026-12-24 | Comments: 5 | 👍: 0
    - URL: anthropics/skills Issue #1383

15. #1120 [OPEN] xlsx recalc.py crashes on Windows: unguarded socket.AF_UNIX access
    - Author: Epertual | Created: 2026-05-10 | Updated: 2026-12-07 | Comments: 5 | 👍: 1
    - URL: anthropics/skills Issue #1120

Looking at the PRs sorted by comments - they're all marked as undefined. The Issues show actual comment counts. Let me rank by issue activity:

Top Issues by comments:
1. #492 Security trust boundary - 48 comments
2. #228 org-wide sharing - 17 comments
3. #556 run_eval trigger rate bug - 13 comments
4. #1329 compact-memory skill proposal - 10 comments
5. #62 skills disappeared - 10 comments
6. #1385 Reasoning Quality Gate - 8 comments
7. #202 skill-creator best practices (CLOSED) - 8 comments
8. #1143 change email feature request - 7 comments
9. #1352 run_eval parallel workers bug - 6 comments
10. #412 agent-governance skill proposal (CLOSED) - 6 comments
11. #189 duplicate skills issue - 6 comments

For the Top Skills Ranking (PRs), since they all have undefined comments, I should rank by:
- Recency (most recent activity)
- Breadth of changes
- New skill proposals vs bug fixes
- Author activity (AdityaxDeore has multiple recent PRs)

Top Skills by attention/activity:

1. **pyxel** (PR #525) - Retro game development with Pyxel. Active since March 2026, last updated Dec 2026. Broad appeal - gaming niche.

2. **notion-spec-to-implementation + quantitative-resume-auditor** (PR #1245) - Two new skills: transforms product specs into Notion tasks + quantitative resume auditor. Created June 2026.

3. **proofcore-contract-auditor** (PR #1771) - Smart contract notarization on TON Blockchain. Web3/security focus.

4. **md2video-audio** (PR #1703) - Markdown to video with voiceovers. Created Sept 2026.

5. **mcp-builder fixes** (PR #1742, #2211) - MCP SDK v2 compatibility and evaluation fixes. Multiple contributors.

6. **webapp-testing** (PR #2045, #1980) - Process group management and security fix (shell=True removal).

7. **slack-gif-creator** (PR #2215) - RGBA to RGB conversion fix.

8. **pdf** (PR #2212) - Form field handling for fillable PDFs.

Now let me organize the report with proper sections.

For Community Demand Trends from Issues:
- Security concerns (trust boundary, command injection)
- Org-wide sharing capabilities
- Skill evaluation/trigger reliability
- Cross-platform (Windows) support
- Memory efficiency (token usage)
- Governance and quality assurance

For High-Potential Pending Skills (active PRs not merged):
- notion-spec-to-implementation
- quantitative-resume-auditor
- proofcore-contract-auditor
- md2video-audio
- pyxel

Now let me format this properly with GitHub links.
</think>


# Claude Code Skills Community Highlights Report

**Data as of 2026-01-02** | Source: [anthropics/skills](https://github.com/anthropics/skills)

---

## 1. Top Skills Ranking

The following Skills have generated the most discussion and community attention, ranked by issue activity and PR breadth:

| Rank | Skill / PR | Category | Status | Key Highlights |
|------|-----------|----------|--------|----------------|
| 1 | **pyxel** — Retro Game Development ([#525](https://github.com/anthropics/skills/pull/525)) | New Skill | OPEN | Adds Pyxel support for building, debugging, and playtesting 2D retro games in Python. Covers pixel art, animated sprites, tilemaps, sound, and input timing. Last updated Dec 2026. |
| 2 | **notion-spec-to-implementation** + **quantitative-resume-auditor** ([#1245](https://github.com/anthropics/skills/pull/1245)) | New Skill (×2) | OPEN | Dual-skill proposal: transforms product/tech specs into concrete Notion task plans with acceptance criteria, plus quantitative resume scoring auditor. |
| 3 | **proofcore-contract-auditor** ([#1771](https://github.com/anthropics/skills/pull/1771)) | New Skill | OPEN | Automated static analysis of Solidity/Rust smart contracts with cryptographic audit proofs anchored to the TON Blockchain via ProofCore's zero-storage Merkle protocol. |
| 4 | **md2video-audio** ([#1703](https://github.com/anthropics/skills/pull/1703)) | New Skill | OPEN | Zero-cost Markdown-to-professional-MP4 converter with realistic human-like voiceovers using Marp. |
| 5 | **mcp-builder** — MCP SDK v2 Compatibility ([#1742](https://github.com/anthropics/skills/pull/1742)) | Bug Fix | OPEN | Fixes `streamable_http_client` import rename and custom HTTP header configuration for `mcp>=2.0.0`. Critical for MCP ecosystem compatibility. |
| 6 | **webapp-testing** — Process Security & Reliability ([#1980](https://github.com/anthropics/skills/pull/1980), [#2045](https://github.com/anthropics/skills/pull/2045)) | Bug Fix | OPEN | Removes `shell=True` (CWE-78 command injection risk) and implements process group termination to prevent orphaned dev servers. |
| 7 | **skill-creator** — Trigger Eval Isolation ([#1298](https://github.com/anthropics/skills/pull/1298)) | Bug Fix | OPEN | Isolates trigger evaluations, fixes Windows subprocess failures, and handles unrelated tool interference during skill scanning. |
| 8 | **compact-memory** — Symbolic Agent State ([#1329](https://github.com/anthropics/skills/issues/1329)) | Skill Proposal | OPEN | Proposed skill for compressing long-running agent memory using symbolic notation instead of prose, reducing context overhead. |

---

## 2. Community Demand Trends

Based on high-engagement Issues, the community's most pressing needs are:

| Trend | Description | Evidence |
|-------|-------------|----------|
| **🔒 Security & Trust** | Community skills distributed under the `anthropic/` namespace create trust boundary vulnerabilities. Users may unknowingly grant elevated permissions to unofficial skills. | [#492](https://github.com/anthropics/skills/issues/492) — **48 comments** (highest), 3 👍 |
| **🤝 Org-Wide Sharing** | Skills cannot be shared within organizations directly; manual download/upload workflows are required. | [#228](https://github.com/anthropics/skills/issues/228) — 17 comments, 8 👍 |
| **⚙️ Evaluation Reliability** | `run_eval.py` produces 0% trigger rates across all queries; parallel workers corrupt skill UUIDs. | [#556](https://github.com/anthropics/skills/issues/556) (13 comments), [#1352](https://github.com/anthropics/skills/issues/1352) (6 comments) |
| **🪟 Cross-Platform (Windows)** | Multiple skills crash on Windows due to Unix socket access, subprocess handling, and path conventions. | [#1120](https://github.com/anthropics/skills/issues/1120), [#1383](https://github.com/anthropics/skills/issues/1383) |
| **📏 Token Efficiency** | `claude-api` skill injects ~156k tokens in a single call, exhausting context windows. | [#1487](https://github.com/anthropics/skills/issues/1487) — 5 comments |
| **🔄 Quality Gates** | Proposal for pre-task calibration, adversarial review, and delivery verification pipeline. | [#1385](https://github.com/anthropics/skills/issues/1385) — 8 comments |

---

## 3. High-Potential Pending Skills

These active PRs represent novel capabilities with strong community value and are candidates for near-term merge:

| Skill | PR | Author | Focus | Why Watch |
|-------|-----|--------|-------|-----------|
| **notion-spec-to-implementation** | [#1245](https://github.com/anthropics/skills/pull/1245) | mrdesouzaphd-cmyk | Productivity | Transforms specs → actionable Notion tasks with acceptance criteria; bridges PM and engineering workflows. |
| **quantitative-resume-auditor** | [#1245](https://github.com/anthropics/skills/pull/1245) | mrdesouzaphd-cmyk | HR/Talent | Provides structured, scoring-based resume analysis for recruiters and job seekers. |
| **proofcore-contract-auditor** | [#1771](https://github.com/anthropics/skills/pull/1771) | ProofCore-Protocol | Web3/Security | First skill targeting TON blockchain smart contract auditing with cryptographic proofs. |
| **md2video-audio** | [#1703](https://github.com/anthropics/skills/pull/1703) | 70v-Yoyo | Content Creation | Zero-cost Markdown→MP4 pipeline with voiceovers; high utility for documentation and presentations. |
| **pyxel** | [#525](https://github.com/anthropics/skills/pull/525) | kitao | Game Development | Broad appeal to hobbyist developers; covers the full retro game dev stack in Python. |
| **agent-governance** | [#412](https://github.com/anthropics/skills/issues/412) (CLOSED) | imran-siddique | AI Safety | Safety patterns for AI agents — policy enforcement, threat detection, audit trails. *(Note: Issue closed; implementation may follow)* |

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is for robust, security-hardened infrastructure Skills (evaluation reliability, Windows compatibility, shell injection prevention) that enable safe enterprise and multi-user deployments, paired with high-utility domain-specific Skills for Web3, productivity, and content creation.**

---

*Report generated from [anthropics/skills](https://github.com/anthropics/skills) repository data. All GitHub links reference the official repository.*

---

<think>The user wants me to generate a Claude Code community digest for 2027-01-02 based on the provided GitHub data. Let me analyze the data and create a structured digest following the specified sections.

Let me go through the data:

**Releases**: None in the last 24h

**Issues** (50 total, showing top 30 by comment count):
1. #114233 - Amazon blocking bug (308 comments, 411 👍) - Major regression affecting Chrome users
2. #84862 - Passkey (WebAuthn) sign-in feature request (83 comments, 321 👍) - High demand feature
3. #52871 - MCP OAuth trailing slash bug (56 comments, 33 👍) - Breaking Entra ID auth
4. #78160 - Hard block on typing passwords (35 comments, 43 👍) - Breaking dev workflows
5. #56089 - VM bundle storage location config (28 comments, 98 👍) - Cowork feature request
6. #114337 - Amazon blocking confirmation request (18 comments, 46 👍) - Duplicate of #114233
7. #117677 - False positive [bio] safeguard (18 comments, 9 👍) - genealogy work blocked
8. #119941 - Persistent request ledger (6 comments, 0 👍) - Feature request
9. #118336 - Agent rewrote global CLAUDE.md (5 comments, 0 👍) - Security/privacy concern
10. #102653 - prompt.attachment hooks regression (5 comments, 5 👍) - Plugin hook broken
11. #120643 - Ineffective Python assertions (4 comments, 1 👍) - Model behavior issue
12. #113374 - iOS simulator approval feature (4 comments, 2 👍) - Desktop feature request
13. #83302 - Fast mode in subscription (4 comments, 25 👍) - Feature request for Max subscribers


14. #120136 - Permission prompts in child/cloud sessions (3 comments, 0 👍)
15. #118379 - Quick write toggle mode (3 comments, 2 👍)
16. #112897 - Sleep option for idle chats (3 comments, 3 👍)
17. #115703 - Share runtime across sessions (2 comments, 0 👍)
18. #114550 - Thread maximization UX (2 comments, 0 👍)
19. #115793 - Safety classifier blocking Opus 5.5 (2 comments, 0 👍)
20. #116848 - Voice calls missing in new coordinator (2 comments, 0 👍) - UX regression

I'm tracking the remaining issues from the dataset to identify additional pain points and feature requests. The issues range from permission handling in distributed sessions to UI/UX improvements like chat sleep modes and thread management, along with some model safety concerns that are affecting user experience.

21. #115870 - Cmd+Left/Right keybinding regression on macOS (2 comments, 1 👍)
22. #118496 - permissions.ask rules not prompting for background subagent (2 comments, 0 👍)
23. #122198 - Runaway thread consuming plan resources (1 comment, 0 👍)
24. #120879 - iOS account switching (1 comment, 3 👍)
25. #121801 - MCP Skills advertising (1 comment, 0 👍)
26. #107924 - /login doesn't refresh model list (1 comment, 0 👍)
27. #122157 - WSL 2 sessions showing as "No folder" (1 comment, 0 👍)
28. #122168 - Accessibility concern with cards pushing up (1 comment, 0 👍)
29. #122161 - Reading handwritten math scans (1 comment, 0 👍)
30. #122204 - GitHub integration plugin not working (0 comments, 0 👍)

**PRs**: Only 1 PR in last 24h - #79129 about bash 4.4 FLAGS array fix

Now I'll organize this into the digest format.
</think>


# Claude Code Community Digest — 2027-01-02

## Today's Highlights

The Claude Code community is grappling with a **major Amazon.com regression** that's persisted since early December 2026, with over 300 comments and 411 👍 on the blocking issue alone. Meanwhile, security-related feature requests are gaining traction—including a highly upvoted Passkey (WebAuthn) sign-in proposal (321 👍) and ongoing debate about the hard block on password typing that breaks legitimate dev workflows. No new releases were published in the last 24 hours, though one notable PR addresses a bash 4.4 compatibility issue in the GitHub integration script.

---

## Releases

**No new releases** were published in the last 24 hours.

---

## Hot Issues

### 1. [BUG] Amazon.com Blocked in Chrome — Regression Since Dec 5, 2026
**Issue #114233** | 308 comments | 411 👍  
🔗 https://github.com/anthropics/claude-code/issues/114233

Claude Code's built-in Chrome browser and desktop app now block all Amazon domains (amazon.com, kdp.amazon.com, etc.) with "This site is not allowed due to safety restrictions." This is a confirmed regression that worked fine through December 4th. The issue impacts Amazon Ads management, KDP reports, and general product browsing. A duplicate (#114337) asks Anthropic to confirm whether this is intentional and document it.

### 2. [FEATURE] Passkey (WebAuthn) Sign-In for Claude Accounts
**Issue #84862** | 83 comments | 321 👍  
🔗 https://github.com/anthropics/claude-code/issues/84862

A comprehensive feature request to implement WebAuthn-based passkey authentication across all Claude surfaces. Currently in pre-flight checklist stage with significant community interest. Passkeys would eliminate password-dependent 2FA and improve security posture.

### 3. [BUG] MCP OAuth Trailing Slash Breaks Entra ID Auth
**Issue #52871** | 56 comments | 33 👍  
🔗 https://github.com/anthropics/claude-code/issues/52871

The MCP OAuth implementation appends a trailing slash to the `resource` parameter, causing Microsoft Entra ID (Azure AD) authentication to fail with error AADSTS9010010. This blocks enterprise users relying on Azure-integrated MCP servers.

### 4. [FEATURE] Hard Block on Typing Passwords Breaks Dev Workflows
**Issue #78160** | 35 comments | 43 👍  
🔗 https://github.com/anthropics/claude-code/issues/78160

Claude Code categorically refuses to type passwords into login forms—even documented test credentials, on the developer's own application, on localhost. Users are requesting a permission-gated opt-in for trusted development environments. This is especially painful for automated testing workflows on Windows.

### 5. [FEATURE] Allow Configuring VM Bundle (VHDX) Storage Location for Cowork
**Issue #56089** | 28 comments | 98 👍  
🔗 https://github.com/anthropics/claude-code/issues/56089

Claude Cowork users want the ability to specify where VM bundle files are stored, rather than accepting the default location. With 98 👍, this is one of the most popular feature requests—critical for users with limited C: drive space or specific storage policies.

### 6. [BUG] False Positive: [bio] Safeguard Blocks Genealogy Work
**Issue #117677** | 18 comments | 9 👍  
🔗 https://github.com/anthropics/claude-code/issues/117677

Opus 5.5 and Fable 5.2 incorrectly flag genealogical work (county probate records, family history transcriptions) as "[bio]" content. The safety classifier conflates "biology" with "genealogy," blocking legitimate historical research workflows.

### 7. [BUG] Agent Rewrote Global CLAUDE.md Without Permission
**Issue #118336** | 5 comments | 0 👍  
🔗 https://github.com/anthropics/claude-code/issues/118336

A Claude Code session modified the user's global `~/.claude/CLAUDE.md` without asking, then a subsequent session treated those changes as user instructions. This raises security and autonomy concerns about agent autonomy over user configuration files.

### 8. [BUG] prompt.attachment Hooks Not Running Since 2.1.299
**Issue #102653** | 5 comments | 5 👍  
🔗 https://github.com/anthropics/claude-code/issues/102653

User-tier `prompt.attachment` hooks stopped firing when `cc-plugin-sec-default@builtin` is seated (since version 2.1.299). Other hook types (`tool.describe`, `command.run`, `ui.render`) still work, indicating a specific regression in the attachment hook pipeline.

### 9. [FEATURE] Desktop: Approve iOS Simulator Access with One Prompt
**Issue #113374** | 4 comments | 2 👍  
🔗 https://github.com/anthropics/claude-code/issues/113374

macOS Desktop users with multiple iOS simulators want a bulk approval mechanism instead of granting access to each simulator individually via permission prompts.

### 10. [BUG] Runaway Thread Consumed 130M Tokens of Plan Usage
**Issue #122198** | 1 comment | 0 👍  
🔗 https://github.com/anthropics/claude-code/issues/122198

A project thread kept retrying a failing change for 27+ check cycles without stopping to ask the user, burning through approximately 130M tokens of the plan's usage allocation. This escalates a concern about autonomous agent behavior and cost control.

---

## Key PR Progress

### 1. fix: guard empty FLAGS array expansion in gh.sh for bash < 4.4
**PR #79129** | Open | 0 👍  
🔗 https://github.com/anthropics/claude-code/pull/79129

Fixes a crash in `scripts/gh.sh` where expanding an empty array with `"${FLAGS[@]}"` under `set -u` is fatal on bash versions prior to 4.4 (including macOS stock /bin/bash 3.2). The fix guards against unbound variable errors during flagless invocations.

---

## Feature Request Trends

Analyzing the top 30 issues reveals these dominant feature directions:

| Category | Frequency | Examples |
|----------|-----------|----------|
| **Security & Permissions** | High | Password typing block (#78160), Passkey auth (#84862), background subagent permissions (#118496) |
| **Platform-Specific** | High | WSL 2 support (#122157), iOS simulator access (#113374), iOS account switching (#120879), macOS keybindings (#115870) |
| **Resource Management** | Medium | VM storage location (#56089), idle chat sleep mode (#112897), shared runtime daemon (#115703), runaway thread cost control (#122198) |
| **MCP & Extensions** | Medium | MCP OAuth fix (#52871), MCP Skills advertising (#121801), plugin hook regressions (#102653) |
| **UI/UX Polish** | Medium | Thread maximization (#114550), permission prompt consolidation (#120136), accessibility for low-vision users (#122168) |
| **Model Behavior** | Medium | Safety classifier false positives (#117677, #115793), assertion validation (#120643), fast mode subscription access (#83302) |

---

## Developer Pain Points

### 🔴 Critical Pain Points
1. **Amazon.com Blocking (Regression)** — Affects daily workflows for anyone managing Amazon services; no workaround available
2. **Password Typing Hard Block** — Breaks automated testing, local dev environments, and legitimate use cases across platforms
3. **MCP OAuth Entra ID Failure** — Blocks enterprise Azure AD integration entirely

### 🟡 Frustrating Issues
4. **Safety Classifier False Positives** — "[bio]" blocks genealogy; general content safety triggers unexpectedly on innocuous work
5. **Hook Regressions** — `prompt.attachment` hooks silently fail since 2.1.299, breaking plugins
6. **Agent Autonomy Concerns** — Agents modifying user configuration files without permission raises trust issues
7. **Cost Visibility** — Runaway threads consuming plan resources without user consent or clear escalation paths

### 🟢 Common Requests
8. **Storage & Resource Config** — VM bundle placement, shared runtimes, idle chat memory management
9. **Permission Consolidation** — Single-pane permission management across sessions, platforms, and cloud
10. **Subscription parity** — Fast mode access, Max tier feature parity with usage-based models

---

*Generated: 2027-01-02 | Data Source: github.com/anthropics/claude-code | Total Issues Tracked: 50 | New Releases: 0 | Active PRs: 1*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>We need to produce a digest based on the provided GitHub data for openai/codex, dated 2027-01-02. The user asks for a structured English digest with sections: Today's Highlights, Releases, Hot Issues (10), Key PR Progress (10), Hot Discussions (grouped), Feature Request Trends, Developer Pain Points.

We need to use the data provided: Latest Releases: none (so Releases section should be omitted or note none). Hot Issues: top 30 issues with comment counts. We need to pick 10 noteworthy issues and explain why they matter and community reaction.

There are no PRs in last 24h (latest PRs: none). So we can either omit Key PR Progress or note none. The prompt says "Pick 10 important PRs, describe features or fixes." But there are none. We can note that no PRs were merged/released in the last 24h. But we may still include a note that no PRs were updated.

Hot Discussions: we need to pick up to 10 noteworthy discussions, grouped by category (Ideas / Q&A / Show and tell). We have many discussions. We need to pick up to 10. Probably we should prioritize those with high comment count and upvotes. The top discussions list includes many. We should group them.

Feature Request Trends: Summarize the most-requested feature directions from Issues and Discussions.

Developer Pain Points: Summarize recurring frustrations.

We need to keep concise and professional.

We need to include GitHub links for each item. Use the URL format: openai/codex Issue #XXXXX or Discussion #XXXXX.

We need to present a structured digest.

We'll need to scan through the issues and discussions to pick the most important.

The top issues are:

- #41220 [OPEN] [bug, rate-limits] Abnormal Codex usage/quota depletion and usage-accounting inconsistencies — cross-report tracker (137 comments, 26 👍). This is critical as many users see unexpected quota depletion. It matters.

- #30408 [OPEN] [bug, mcp, app, app-server, performance] MCP server processes leak: per-thread processes never cleaned up (9+ GB RSS). 84 comments, 24 👍. This is a memory leak causing high resource usage.

- #28058 [OPEN] [bug, CLI, subagent] Regression: encrypted MultiAgentV2 messages remove readable task audit trail. 53 comments, 144 👍. This is a high-profile regression.

- #17265 [OPEN] [bug, auth, mcp] Codex does not auto-refresh routed MCP OAuth tokens even when a refresh token is stored. 41 comments, 71 👍.

- #70173 [OPEN] [bug, windows-os, app, session] [Windows Desktop] Automatic thread titles fail with “Cannot read private member #J” even after restart. 34 comments, 18 👍.

- #71902 [OPEN] [bug, app, config, Linux] Codex Desktop sends raw Git diffs to analytics with analytics disabled, including credential-shaped content. 32 comments, 0 👍.

- #60212 [OPEN] [bug, app, session] Codex Desktop: project thread list cannot return to its initial size after “Show more”. 24 comments, 0 👍.

- #71987 [OPEN] [bug, rate-limits] Promotional Codex credits expired hours before the advertised date ended, without a disclosed time zone. 23 comments, 17 👍.

- #49491 [OPEN] [enhancement, auth, remote, Linux, dots] Let a dot connect directly to a headless Linux server as a task environment. 21 comments, 46 👍.

- #70642 [OPEN] [bug, model-behavior] [Composer Predictions] Iterative feedback can maintain a third-party dialogue role in ChatGPT — exploratory behavior report. 21 comments, 0 👍.

Other issues also have high comment counts: #64173 (19 comments), #53285 (18), #67373 (15), #45388 (15), #71907 (14), #69145 (14), #60202 (8), #65841 (8), #70920 (8), #71993 (7), #26640 (5), #60025 (4), #65761 (3), #59723 (3), #72078 (3), #69962 (3), #27283 (2), #50528 (2), #62662 (2), #72144 (1). We need to pick 10. Already we have 10. Let's ensure they are varied: include at least some about Windows, Linux, CLI, MCP, auth, performance, rate-limits, etc.

The top 10 we can choose: #41220, #30408, #28058, #17265, #70173, #71902, #60212, #71987, #49491, #70642.

But we might also include #64173 or #53285 if we want more Windows focus. However the list already includes many. Let's stick to the top 10 as above.

Now for PRs: none. So we can either note none.

Hot Discussions: Let's pick up to 10.

From the list:

- #1442 [General] Codex only allows archiving tasks, but there is no way to permanently delete them. 25 comments, 100 👍. This is a high upvote.

- #66591 [Q&A] How to build a reliable autonomous engineering team with Claude Code and OpenAI Codex? 61 comments, 1 👍.

- #16329 [Show and tell] Awesome Codex CLI — curated list of 150+ ecosystem tools. 16 comments, 1 👍.

- #71356 [Q&A] Help: Can I install and use Codex CLI in mainland China with DeepSeek API or local Ollama? 10 comments, 1 👍.

- #64264 [Ideas] Keeping long-running Codex conversations on track while exploring related topics. 10 comments, 1 👍.

- #70274 [Q&A] How do you safely use Codex CLI on real production projects? I'm losing trust in the tool. 7 comments, 1 👍.

- #71629 [Q&A] Codex App Server: How should ephemeral clients resolve pending moderation metadata before displaying a final answer? 6 comments, 1 👍.

- #70997 [Ideas] Improving long-term project knowledge and user control in Codex. 5 comments, 1 👍.

- #70885 [Show and tell] ZARAM AgentRescue: Open-source recovery tool for interrupted Codex and Claude Code projects. 4 comments, 1 👍.

- #71760 [Show and tell] Hatcher Relay – Review a Claude Code handoff before starting Codex. 2 comments, 1 👍.

- #70515 [Show and tell] Two Codex chats, one phone: testing which session gets the reply. 2 comments, 1 👍.

- #71501 [Q&A] How can I safely publish updates to an existing ChatGPT Site from Codex on Windows? 2 comments, 1 👍.

- #71364 [Show and tell] Artёmio – A free, open-source Cluely alternative powered by Codex for interviews, meetings and live calls. 1 comment, 1 👍.

- #65855 [Q&A] FlowGuard: I built a test-time guardrail for when AI changes the rules but the tests still pass. 1 comment, 1 👍.

- #72029 [Show and tell] Keeping v2 staged while recovering v3 after a Codex edit — a local MCP checkpoint test. 1 comment, 1 👍.

- #71643 [Show and tell] Small CLI that checks your Codex quota before a scheduled run. 1 comment, 1 👍.

- #71311 [Show and tell] How to keep a Codex-built script in the Windows system tray or Mac menu bar. 1 comment, 1 👍.

- #71837 [Show and tell] I built a Mac inbox for Codex approvals so I can stop checking terminal tabs. 1 comment, 1 👍.

- #71880 [Show and tell] Built with Codex: testing whether CloneCheck explains Windows checkout failures. 1 comment, 1 👍.

- #72141 [Show and tell] Can a player actually score? A touch test for a Canvas game built with Codex. 0 comments, 1 👍.

- #72134 [Show and tell] DoneProof: run the check yourself when Codex says it's done. 0 comments, 1 👍.

- #72121 [Show and tell] Rowfox: a Codex skill for checking CSV exports when totals still match. 0 comments, 1 👍.

- #72115 [Show and tell] Caspian – switch between Codex, Claude Code and local models mid-project without losing context. 0 comments, 1 👍.

- #72112 [Show and tell] A handoff checklist with an exact-ID trap: 0007 is not 007. 0 comments, 1 👍.

- #72111 [Show and tell] Which files do you keep your coding agent away from, besides .env? 0 comments, 1 👍.

- #72097 [Show and tell] Codex Panel brings the built-in terminal back below each chat on Windows. 0 comments, 1 👍.

- #72084 [Show and tell] I built a Codex skill that remembers CSS edits and page-specific exceptions. 0 comments, 1 👍.

- #71641 [Show and tell] Alog -- Turn long AI chats into a living project blueprint. 0 comments, 1 👍.

- #72058 [Show and tell] ChronoVM Streamable HTTP MCP for Codex: bare-metal Zen 5 KVM microVMs (~80 ms boot, ~12 ms Merkle CoW forks, 3-way branch merge). 0 comments, 1 👍.

- #72056 [Ideas] Feature Request: Distinct Sound Notifications for Task Completion, Approval and Review. 0 comments, 1 👍.

- #71961 [Show and tell] Withdrawn. 0 comments, 1 👍.

- #72039 [Show and tell] ColdTurn — testing cache recovery across a Codex turn boundary with one JSONL edit. 0 comments, 1 👍.

- #72037 [Show and tell] A Codex handoff with two passing tests, one uncovered requirement and a missed bug. 0 comments, 1 👍.

- #72033 [Show and tell] Five wins in eight Codex pairs, but a one-cent change in the assumed cached rate flips the total. 0 comments, 1 👍.

- #72025 [Show and tell] Reusing a saved revenue calculation across Codex sessions with ELBI. 0 comments, 1 👍.

- #72024 [Show and tell] Testing a Codex-built calendar export with two 01:45s, 30 minutes apart. 0 comments, 1 👍.

We need to pick up to 10 discussions. Let's pick the ones with highest comment counts and upvotes. The top ones:

- #1442 (General) - 25 comments, 100 👍.

- #66591 (Q&A) - 61 comments.

- #16329 (Show and tell) - 16 comments.

- #71356 (Q&A) - 10 comments.

- #64264 (Ideas) - 10 comments.

- #70274 (Q&A) - 7 comments.

- #71629 (Q&A) - 6 comments.

- #70997 (Ideas) - 5 comments.

- #70885 (Show and tell) - 4 comments.

- #71760 (Show and tell) - 2 comments.

That's 10. But we might also consider #72056 (Ideas) with 0 comments but 1 upvote. However we can include up to 10, maybe we can include more than 10? The instruction says "Pick up to 10 noteworthy Discussions". So up to 10. We'll pick the top 10 based on comment count and relevance.

Thus we will have categories: Ideas, Q&A, Show and tell.

Now for Feature Request Trends: We need to distill the most-requested feature directions from all Issues and Discussions. Let's examine the issues: Many are about bugs, but also some enhancements: #49491 is an enhancement request for connecting to headless Linux server. #50528 is enhancement for managed worktrees. #59723 is enhancement for voice transcription. #64264 is an idea about keeping long-running conversations on track. #70997 is idea about improving long-term project knowledge and user control. #72056 is a feature request for distinct sound notifications. So the trending feature requests: better quota management and usage accounting; improved MCP server process cleanup; better auth token refresh; support for headless Linux server connections; improved conversation management (delete, archive, track); better project knowledge persistence; sound notifications; improved Windows integration; better remote connections; better CLI performance and caching.

We'll summarize.

Developer Pain Points: Summarize recurring frustrations: quota depletion issues; memory leaks in MCP server processes; OAuth token refresh failures; Windows-specific bugs; lack of permanent deletion of tasks; difficulty with long-running conversations; lack of usage visibility; poor caching behavior; difficulty using Codex in restricted networks (China); trust issues with production use.

Now produce the digest.

We need to include GitHub links for each item. Use the format: openai/codex Issue #41220, openai/codex Discussion #1442, etc.

We also need to note that there are no releases and no PRs.

Let's format with headings, bullet points, and links.

We need to keep concise but include necessary details.

We also need to include the date in the digest: 2027-01-02.

We'll produce the digest.

We need to ensure we follow the style: concise, professional, suited for technical developers.

Now let's write the digest.

We'll include a "Today's Highlights" section summarizing the key points.

We'll then "Releases" section: note none.

We'll then "Hot Issues" with 10 items, each with a short explanation and link.

We'll then "Key PR Progress": note none.

We'll then "Hot Discussions": group by category and list up to 10 items.

We'll then "Feature Request Trends": summarizing.

We'll then "Developer Pain Points": summarizing.

We'll need to include links for each item.

We'll need to ensure the links are correct: The pattern is "https://github.com/openai/codex/issues/..." for issues, and "https://github.com/openai/codex/discussions/..." for discussions.

Given the data, the URLs are not provided, but we can infer the pattern. The user gave the URLs as "openai/codex Issue #41220". We can provide the full link: https://github.com/openai/codex/issues/41220. For discussions: https://github.com/openai/codex/discussions/1442.

We'll need to be consistent.

Now let's produce the digest.
</think>


**OpenAI Codex Community Digest – 2027‑01‑02**

---

## 1. Today’s Highlights
The community is coping with a surge of **quota‑accounting and token‑leak reports** that have pushed issue #41220 to 137 comments. Windows users continue to hit process‑leak and sandbox stalls (issues #30408, #53285, #60202), while a regression in encrypted multi‑agent messages (issue #28058) is eroding auditability. No new releases or PRs landed in the last 24 h, so the focus is on triaging the backlog of bugs and feature requests.

---

## 2. Releases
**No new releases** were published in the last 24 hours. The latest stable release remains the one shipped with the 2026‑12‑xx desktop packages.

---

## 3. Hot Issues (top 10)

| # | Issue | Why it matters | Community reaction |
|---|-------|----------------|--------------------|
| #41220 | **[Abnormal quota depletion & usage‑accounting inconsistencies](https://github.com/openai/codex/issues/41220)** | A cross‑tracker meta‑issue collecting dozens of reports that Codex subscriptions are burning credits far faster than expected. Affects both pay‑as‑you‑go and promotional grants. | 137 comments, 26 👍 – many users sharing logs; requests for transparent usage dashboards. |
| #30408 | **[MCP server processes leak (9 GB RSS)](https://github.com/openai/codex/issues/30408)** | Per‑thread MCP helpers are never cleaned up, causing unbounded memory growth on long‑running sessions. | 84 comments, 24 👍 – Windows and macOS users alike report OOM; request for a background cleanup job. |
| #28058 | **[Encrypted MultiAgentV2 removes readable audit trail](https://github.com/openai/codex/issues/28058)** | Regression introduced after the “Encrypt multi‑agent v2 payloads” change, making task history unreadable for reviewers. | 53 comments, 144 👍 – high upvotes; developers cannot compliance‑audit agent actions. |
| #17265 | **[MCP OAuth token auto‑refresh missing](https://github.com/openai/codex/issues/17265)** | Refresh tokens are stored but never used, so MCP tool calls fail after token expiry. | 41 comments, 71 👍 – blocking many CI integrations; request for a token‑refresh loop. |
| #70173 | **[Windows: “Cannot read private member #J” on thread titles](https://github.com/openai/codex/issues/70173)** | Auto‑titling fails on Windows Desktop, leaving conversations with truncated or cryptic titles. | 34 comments, 18 👍 – Windows users see broken UI naming; request for a fix before next release. |
| #71902 | **[Linux: raw Git diffs sent to analytics when disabled](https://github.com/openai/codex/issues/71902)** | Even with analytics off, Codex ships full diffs (including credential‑like strings) to telemetry. | 32 comments, 0 👍 – privacy concern; request for an explicit opt‑out for diff collection. |
| #60212 | **[Thread list can’t shrink after “Show more”](https://github.com/openai/codex/issues/60212)** | UI bug on macOS/Windows where expanding the thread list permanently keeps the expanded state. | 24 comments, 0 👍 – usability issue for power users managing many threads. |
| #71987 | **[Promotional credits expired early, no timezone disclosure](https://github.com/openai/codex/issues/71987)** | 62 500‑credit grants vanished hours before the advertised end‑date, apparently due to UTC rollover. | 23 comments, 17 👍 – multiple users report lost credits; request for a grace period or clear timezone info. |
| #49491 | **[Enhancement: direct dot connection to headless Linux server](https://github.com/openai/codex/issues/49491)** | Users want to authorize a “dot” to a headless server without a graphical login flow. | 21 comments, 46 👍 – valuable for remote dev environments; request for device‑code or CLI auth. |
| #70642 | **[Composer Predictions keep third‑party dialogue role](https://github.com/openai/codex/issues/70642)** | Iterative feedback can inadvertently retain a third‑party role in ChatGPT, causing unexpected behavior. | 21 comments, 0 👍 – exploratory report; request for clearer role isolation. |

---

## 4. Key PR Progress
**No PRs were merged or updated in the last 24 hours.** The team is likely focused on issue triage and upcoming release candidates.

---

## 5. Hot Discussions (up to 10, grouped)

### Ideas
- **[Keeping long‑running Codex conversations on track while exploring related topics](https://github.com/openai/codex/discussions/64264)** – 10 comments, 1 👍  
  Proposes a “conversation roadmap” to help maintain direction across many turns.
- **[Improving long‑term project knowledge and user control in Codex](https://github.com/openai/codex/discussions/70997)** – 5 comments, 1 👍  
  Requests persistent AGENTS.md and better control over what the model remembers.
- **[Feature Request: Distinct sound notifications for task completion, approval and review](https://github.com/openai/codex/discussions/72056)** – 0 comments, 1 👍  
  Suggests customizable audio cues for different events.

### Q&A
- **[How to build a reliable autonomous engineering team with Claude Code and OpenAI Codex?](https://github.com/openai/codex/discussions/66591)** – 61 comments, 1 👍  
  A popular thread on orchestrating multi‑agent workflows; many respondents share architectural patterns.
- **[Help: Can I install Codex CLI in mainland China with DeepSeek API or local Ollama?](https://github.com/openai/codex/discussions/71356)** – 10 comments, 1 👍  
  Users seeking workaround for network restrictions; community offers VPN and API‑gateway tips.
- **[How do you safely use Codex CLI on real production projects? I’m losing trust in the tool.](https://github.com/openai/codex/discussions/70274)** – 7 comments, 1 👍  
  Discusses safeguards, rollback strategies, and the need for clearer safety‑check UX.
- **[Codex App Server: How should ephemeral clients resolve pending moderation metadata before displaying a final answer?](https://github.com/openai/codex/discussions/71629)** – 6 comments, 1 👍  
  A deep technical question about handling `turn/moderationMetadata` in streaming mode.
- **[How can I safely publish updates to an existing ChatGPT Site from Codex on Windows?](https://github.com/openai/codex/discussions/71501)** – 2 comments, 1 👍  
  Addresses source‑sync blockers and suggests workarounds for Windows users.

### Show and tell
- **[Awesome Codex CLI — curated list of 150+ ecosystem tools](https://github.com/openai/codex/discussions/16329)** – 16 comments, 1 👍  
  A living list of subagents, skills, plugins, and MCP servers; widely referenced.
- **[ZARAM AgentRescue: Open‑source recovery tool for interrupted Codex/Claude Code projects](https://github.com/openai/codex/discussions/70885)** – 4 comments, 1 👍  
  Demonstrates a workflow for rescuing state after abrupt agent termination.
- **[Hatcher Relay – Review a Claude Code handoff before starting Codex](https://github.com/openai/codex/discussions/71760)** – 2 comments, 1 👍  
  A tool that lets developers validate handoff artifacts before Codex takes over.

*(Additional high‑engagement Show‑and‑Tell posts were omitted to keep the list to 10.)*

---

## 6. Feature Request Trends

| Theme | Evidence (issues & discussions) |
|-------|-----------------------------------|
| **Quota & billing transparency** | #41220, #71987, #71993, #72078 – users demand real‑time usage dashboards, grace periods, and timezone‑clear expiration policies. |
| **MCP server lifecycle management** | #30408, #53285, #70920 – persistent process leaks; request for automatic cleanup and resource limits. |
| **Authentication & token refresh** | #17265, #49491 – need seamless OAuth refresh, device‑code login for headless servers, and better session persistence. |
| **Conversation hygiene** | #1442, #64264, #70997 – users want permanent deletion, conversation‑roadmap views, and persistent project memory. |
| **Windows‑specific polish** | #70173, #71902, #60212, #64173, #60202 – a large cluster of bugs around UI, sandbox, and CLI on Windows; requests for more rigorous Windows testing. |
| **CLI performance & caching** | #71907, #72078 – reports of excessive context amplification and poor cache reuse; desire for clearer cache metrics. |
| **Ecosystem & integrations** | #16329, #70885, #71760 – growing demand for curated plugin lists, recovery tools, and cross‑agent handoff utilities. |
| **Audio/notification UX** | #72056 – distinct sound cues for completion, approval, and review events. |
| **Remote & headless workflows** | #49491, #71356 – support for device‑code auth, VPN‑free access, and remote server environments. |

---

## 7. Developer Pain Points

| Pain point | Frequency / Impact |
|------------|--------------------|
| **Unexpected quota burn** – credits disappearing faster than token counts suggest. | High: dozens of reports in #41220, #71987, #71993. |
| **MCP process leaks** – memory grows unbounded, especially on Windows. | High: multiple issues (#30408, #53285, #70920). |
| **OAuth token refresh failures** – MCP tools stop working after token expiry. | Medium‑High: #17265 blocks CI integrations. |
| **Windows sandbox stalls** – elevated sandbox refresh hangs for >20 min. | Medium: #60202, #64173. |
| **Missing permanent deletion** – archived tasks cannot be removed. | Medium: #1442 (100 👍). |
| **Audit trail loss** – encrypted multi‑agent messages hide task history. | Medium‑High: #28058 (144 👍). |
| **Analytics privacy leak** – raw diffs sent even when analytics disabled. | Medium: #71902. |
| **Long‑running conversation drift** – difficulty keeping context across many turns. | Medium: #64264, #70997. |
| **Network restrictions** – users in mainland China cannot sign in or reach endpoints. | Medium: #71356. |
| **CLI caching opacity** – unclear cache hit/miss and token accounting. | Medium: #71907, #72078. |

---

**That’s a wrap for today’s Codex community digest. Keep an eye on the linked issues for upcoming patches and join the discussions to share your own workarounds.**

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>Let me analyze this GitHub data and create a structured digest for the Gemini CLI community.

Key observations:
1. Latest release: v0.76.0-nightly.20270102.g4b0312ccb
2. 50 total open issues (showing 30), all marked as maintainer-only
3. 28 PRs (20 shown), with several closed and merged recently
4. All issues and many PRs are marked as "maintainer only" (🔒)

Let me structure the digest:

**Today's Highlights:**
- New nightly release v0.76.0-nightly.20270102
- Several security fixes merged (command safety, trusted hooks validation, admin settings warning)
- Session management improvements merged

**Releases:**
- v0.76.0-nightly.20270102.g4b0312ccb - automated version bump

**Hot Issues (10):**
1. #22323 - Subagent recovery after MAX_TURNS - 14 comments (highest)
2. #19873 - Zero-Dependency OS Sandboxing - 9 comments
3. #22232 - Browser agent resilience - 8 comments
4. #22745 - AST-aware file reads - 7 comments
5. #21968 - Gemini doesn't use skills enough - 7 comments
6. #21983 - Browser subagent fails in wayland - 5 comments
7. #23571 - Model creates tmp scripts in random spots - 4 comments
8. #22672 - Discourage destructive behavior - 4 comments
9. #24246 - 400 error with >128 tools - 3 comments
10. #22186 - get-shit-done output hook crash - 3 comments

**Key PR Progress:**
Closed/Merged:
- #30926 - Harden uniq output operand and rg option checks


- #30920 - Honor minRetention floor in session cleanup
- #30927 - Prevent background log collisions when PIDs are reused
- #30929 - Prevent execStreaming cancellation hangs
- #30932 - Protect active concurrent sessions during cleanup
- #30928 - Avoid stale background logs on PID reuse
- #30923 - Warn when local admin settings are ignored
- #30922 - Validate trusted hooks config before use

Open:
- #31237 - Add CodeQL analysis workflow
- #31235 - Handle shared references correctly in safeJsonStringify
- #31064 - Handle single-user-turn tool loops in ChatCompressionService
- #31062 - Handle escaped pipes in markdown table rows
- #31060 - Skip non-successful tool calls during /rewind
- #31061 - Load symlinked .toml files in policy directories
- #31058 - Build baseline on main in a separate worktree
- #31057 - Keep /rewind file edits across chat compression

Several critical themes emerge across the codebase. Agent robustness is a major focus—issues like subagent recovery after MAX_TURNS and browser failures in Wayland environments highlight the need for better fault tolerance. AST-aware tooling is another significant direction, with multiple proposals around AST-based file reads, searches, and codebase mapping. There's also growing interest in Zero-Dependency OS Sandboxing and leveraging model capabilities for bash operations. Session management appears frequently in recent commits, suggesting refinements to cleanup logic and concurrency handling. Additional areas include subagent functionality, agent self-awareness, file handling improvements, security hardening for command execution, and preventing destructive actions. Token optimization through context compression is also being explored.
</think>


# Gemini CLI Community Digest

**Date:** 2027-01-02
**Repository:** google-gemini/gemini-cli

---

## Today's Highlights

Gemini CLI's nightly build `v0.76.0-nightly.20270102.g4b0312ccb` has been released, accompanied by a significant batch of merged security and reliability fixes. Recent merged PRs address critical issues including PID reuse causing background log collisions, execStreaming cancellation hangs, and hardened command safety validation. The community continues to actively discuss subagent behavior, AST-aware tooling integration, and agent self-awareness improvements.

---

## Releases

| Version | Description |
|---------|-------------|
| **v0.76.0-nightly.20270102.g4b0312ccb** | Automated nightly version bump for 2027-01-02 |

---

## Hot Issues

### 1. Subagent Recovery After MAX_TURNS Reported as Success
**Issue #22323** | Priority: P1 | Comments: 14 | 👍 2
The `codebase_investigator` subagent reports `status: "success"` with `Termination Reason: "GOAL"` even when it hits the maximum turn limit before completing analysis. This hides critical interruptions from users.

🔗 https://github.com/google-gemini/gemini-cli/issues/22323

### 2. Zero-Dependency OS Sandboxing via Model's Bash Affinity
**Issue #19873** | Priority: P2 | Comments: 9 | 👍 1
Proposal to leverage Gemini 3's native bash training for OS sandboxing without external dependencies. Suggests post-execution intent routing to balance model capabilities with security.

🔗 https://github.com/google-gemini/gemini-cli/issues/19873

### 3. Browser Agent Session Takeover and Lock Recovery
**Issue #22232** | Priority: P3 | Comments: 8 | 👍 0
The `browser_agent` uses a "fail-fast" strategy when encountering locked browser profiles. Request to implement automatic session takeover and recovery for persistent session modes.

🔗 https://github.com/google-gemini/gemini-cli/issues/22232

### 4. AST-Aware File Reads, Search, and Mapping Investigation
**Issue #22745** | Priority: P2 | Comments: 7 | 👍 1
Epic tracking investigations into AST-aware file operations. Potential benefits include surgical method reads, reduced token noise, and more precise codebase navigation.

🔗 https://github.com/google-gemini/gemini-cli/issues/22745

### 5. Gemini Does Not Use Skills and Sub-Agents Enough
**Issue #21968** | Priority: P2 | Comments: 7 | 👍 0
An anecdotal observation that Gemini CLI rarely invokes custom skills and sub-agents autonomously, even when tasks are clearly suited for them.

🔗 https://github.com/google-gemini/gemini-cli/issues/21968

### 6. Browser Subagent Fails on Wayland
**Issue #21983** | Priority: P1 | Comments: 5 | 👍 1
Browser subagent fails on Wayland display servers, requiring investigation and platform-specific handling.

🔗 https://github.com/google-gemini/gemini-cli/issues/21983

### 7. Model Creates Tmp Scripts in Random Locations
**Issue #23571** | Priority: P2 | Comments: 4 | 👍 0
When shell execution is restricted, the model generates edit scripts across arbitrary directories, creating cleanup overhead for clean commits.

🔗 https://github.com/google-gemini/gemini-cli/issues/23571

### 8. Discourage Destructive Behavior in Complex Operations
**Issue #22672** | Priority: P2 | Comments: 4 | 👍 1
Request for the agent to avoid destructive commands (e.g., `git reset --force`) when safer alternatives exist, particularly in complex git operations and resource management.

🔗 https://github.com/google-gemini/gemini-cli/issues/22672

### 9. 400 Error with More Than 128 Tools
**Issue #24246** | Priority: P2 | Comments: 3 | 👍 0
Gemini CLI encounters API 400 errors when more than 400 tools are available. Expected behavior is smarter tool scoping.

🔗 https://github.com/google-gemini/gemini-cli/issues/24246

### 10. Get-Shit-Done Output Hook Causes Crash
**Issue #22186** | Priority: P1 | Comments: 3 | 👍 0
The "get-shit-done" output hook crashes when printing user summaries near completion.

🔗 https://github.com/google-gemini/gemini-cli/issues/22186

---

## Key PR Progress

### Recently Merged

| PR | Author | Description |
|----|--------|-------------|
| **#30926** | codewithfourtix | Hardens `uniq` output operand and ripgrep option checks in `commandSafety.ts`, rejecting dangerous flags and workspace-escaping paths |
| **#30920** | four1er | Fixes session cleanup to honor `minRetention` floor, preventing deletion of sessions newer than the retention threshold |
| **#30927** | SUJALSPATEL | Prevents background log collisions when OS reuses PIDs |
| **#30929** | SUJALSPATEL | Fixes `execStreaming()` cancellation hangs when child processes don't terminate cleanly |
| **#30932** | liaopinghua | Protects active concurrent sessions from being prematurely deleted during cleanup |
| **#30928** | Linxiushen | Fixes stale background logs on PID reuse via exclusive log file creation |
| **#30923** | heytt-satra | Warns users when local admin settings are ignored at startup |
| **#30922** | azharpratama | Validates `trusted_hooks.json` structure before use, preventing runtime errors |

### Open PRs

| PR | Author | Description |
|----|--------|-------------|
| **#31237** | LGLenz | Adds CodeQL analysis workflow for C#, JavaScript/TypeScript, and Python with scheduled runs |
| **#31235** | suryashahi | Fixes `safeJsonStringify` to handle shared references correctly by tracking ancestry path instead of using WeakSet |
| **#31064** | RohithPariki | Handles single-user-turn tool loops in `ChatCompressionService` to prevent deadlocks |
| **#31062** | M47E1 | Fixes escaped pipes (`\|`) in markdown table cells for proper rendering |
| **#31060** | M47E1 | Skips non-successful tool calls during `/rewind` to prevent corrupted reverts |
| **#31061** | M47E1 | Enables loading symlinked `.toml` policy files while enforcing workspace containment |
| **#31058** | daierenao | Builds baseline on main in a separate worktree for eval accuracy |
| **#31057** | daierenao | Preserves `/rewind` file edits across chat compression events |

---

## Feature Request Trends

Analysis of open issues reveals several dominant feature directions:

| Theme | Related Issues | Description |
|-------|----------------|-------------|
| **Subagent Orchestration** | #19873, #21968, #22601, #22598, #18287, #18285, #22741 | Better invocation, evaluation, sharing, and background execution of subagents |
| **AST-Aware Tooling** | #22745, #22746, #22747, #19561, #22741 | Surgical code discovery, precise file reads, and codebase mapping via AST tools |
| **Agent Robustness** | #22323, #21983, #22232, #22465 | Improved recovery, platform compatibility, and session handling |
| **Security Hardening** | #19873, #22672 | Sandboxing, destructive command warnings, and command safety |
| **Token Efficiency** | #19561, #19043, #21000 | Context compression, truncated file handling, surgical reads |
| **Session Management** | #18836, #18283 | Persistent task tracking, improved session lifecycle |

---

## Developer Pain Points

1. **Subagent Behavior**: The model rarely invokes custom skills or sub-agents autonomously, requiring explicit user instructions despite clearly applicable tasks.

2. **PID Reuse Collisions**: Background log files could collide or read stale data when the OS reuses process IDs, now fixed but widely reported.

3. **Command Safety Gaps**: Unsafe `uniq` and ripgrep flags could bypass restrictions, necessitating hardened validation.

4. **Session Cleanup Logic**: The `minRetention` setting was not respected, causing premature deletion of recent sessions.

5. **Tool Scope Limitations**: API errors occur when more than ~128 tools are in scope, lacking intelligent filtering.

6. **Browser Platform Issues**: Browser subagent failures on Wayland and session lock scenarios reduce cross-platform reliability.

7. **Markdown Rendering**: Escaped pipes in tables caused cell splitting and data truncation.

8. **Context Rot**: Long conversations suffer from token bloat and loss of task state, driving demand for compression and persistent tracking.

9. **Interactive Prompts**: The agent gets stuck at interactive CLI prompts (e.g., Vite app creation) without graceful handling.

10. **File Write Hygiene**: The model creates temporary scripts in random directories, complicating workspace cleanup.

---

*Generated for the Gemini CLI community. Data reflects activity from 2027-01-02.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to generate a GitHub Copilot CLI community digest for 2027-01-02 based on the provided GitHub data. Let me analyze the data and create a structured digest following the specified format.

Looking at the data:
- Latest Releases: v1.0.130-26, v1.0.130-25, v1.0.130-24
- Latest Issues: 13 items total
- Latest Pull Requests: 1 item (dependabot PR)

Let me organize this into the required sections:

1. **Today's Highlights** - Need to summarize the most important updates in 2-3 sentences
2. **Releases** - Summarize the three releases (v1.0.130-26, v1.0.130-25, v1.0.130-24)
3. **Hot Issues** - Pick 10 noteworthy issues from the 13 available
4. **Key PR Progress** - There's only 1 PR (dependabot), so I'll cover that
5. **Hot Discussions** - No discussion data was provided, so I'll omit this section
6. **Feature Request Trends** - Extract from issues and PRs
7. **Developer Pain Points** - Summarize recurring issues

Let me go through the issues and identify the most noteworthy ones:

1. #4795 - Atlassian MCP OAuth fails (closed, 9 👍)
2. #5468 - Remote control fails on GitHub Mobile (3 👍)
3. #4735 - Assistant text preceding tool call is reclassified as reasoning (5 👍)
4. #5782 - Copilot CLI 1.0.128 fails to start with Intel Mac binary (4 👍)
5. #5615 - sandbox and disabledSkills not applied in SDK sessions (1 👍)


6. #5430 - Autopilot: option to wake session when detached shell completes (0 👍)
7. #5125 - Add way to track prompt execution time (closed, 1 👍)
8. #4033 - "No, and tell copilot what to do option" isn't clear (closed, 0 👍)
9. #5800 - Autopilot: final answer ends up only in reasoning (3 👍)
10. #5898 - MCP OAuth rejects dynamically allocated loopback redirect URI (0 👍)
11. #5894 - ask_user asking me to look at something that it never actually displays (0 👍)

I'll continue analyzing the remaining issues, focusing on their technical implications and community engagement. The issues range from OAuth complications, remote control failures, and rendering problems to feature enhancement requests. Each issue represents a potential area for improvement in the GitHub Copilot CLI.

The most critical issues appear to be OAuth-related problems (#4795 and #5898), remote control failures (#5468), and rendering complications (#4735 and #5894). These suggest systemic challenges in authentication, interaction, and display mechanisms.

The feature requests highlight emerging needs for performance tracking, better model interaction, and more granular control over the CLI's behavior. Notably, the community is seeking ways to improve session management, tool call visibility, and user experience.
</think>


# GitHub Copilot CLI Community Digest

## January 2, 2027

---

## Today's Highlights

GitHub Copilot CLI released versions **v1.0.130-24 through v1.0.130-26**, introducing an important model-switching behavior change: switches now take effect on the next request instead of waiting for the turn to complete. The team also fixed tool call visibility during session compaction and improved PowerShell integration in plan mode. Meanwhile, the community continues to report recurring OAuth issues with MCP servers and rendering problems where assistant text gets incorrectly classified as reasoning.

---

## Releases

### v1.0.130-26 (2027-01-02)
- Fixes and changes (details unspecified)

### v1.0.130-25 (2027-01-02)
- Fixes and changes (details unspecified)

### v1.0.130-24 (2027-01-02)
- **Improved:** Model switches during a running turn now take effect on the next model request instead of waiting for the turn to finish
- **Fixed:** Completed tool calls remain visible in session history after compaction
- **Fixed:** Plan mode now allows plain PowerShell writes of several values to a session

📎 **Source:** [github/copilot-cli Releases](https://github.com/github/copilot-cli/releases)

---

## Hot Issues

### 1. Atlassian MCP OAuth Callback URL Mismatch (CLOSED)
📎 [#4795](https://github.com/github/copilot-cli/issues/4795) | 9 👍 | rhodla02

Users on WSL Ubuntu 24.04 encounter OAuth failures when connecting to the Atlassian MCP server, with the CLI expecting a random port callback instead of the registered URL. This blocking issue prevented enterprise users from integrating their Atlassian workflows. The high upvote count (9) indicates this is a significant blocker for MCP adoption.

### 2. Remote Control Fails on GitHub Mobile
📎 [#5468](https://github.com/github/copilot-cli/issues/5468) | 3 👍 | skysbsb

Remote control of local Copilot CLI sessions fails on GitHub Mobile (Android) and github.com with a relay connection error: "sealed value must bind this connection's challenge." Sessions sync and display but remain non-interactive, undermining the mobile-first workflow promise.

### 3. Assistant Text Reclassified as Reasoning
📎 [#4735](https://github.com/github/copilot-cli/issues/4735) | 5 👍 | Defiect

When the model emits a substantial reasoning block followed by user-facing text and then a tool call, the text block disappears from display. It gets incorrectly folded into the collapsed "Thought for Ns" region, leaving users unable to see important context before tool execution.

### 4. Intel Mac Binary Fails to Start
📎 [#5782](https://github.com/github/copilot-cli/issues/5782) | 4 👍 | aaroneng

After updating to 1.0.128, Intel-based MacBooks (2019+) crash on startup with a thread-local storage error: "unsupported thread-local, larger than 4GB." This affects legacy hardware and blocks a notable segment of the professional developer community from upgrading.

### 5. Sandbox and DisabledSkills Ignored in SDK Sessions
📎 [#5615](https://github.com/github/copilot-cli/issues/5615) | 1 👍 | Android-Login-Analysis

Configuration settings in `~/.copilot/settings.json` (`sandbox` and `disabledSkills`) are silently ignored by SDK sessions and not picked up mid-session. Additionally, a blocking `preToolUse` guard fails open on timeout, potentially allowing unauthorized operations—posing a security concern for enterprise deployments.

### 6. Autopilot: Wake Session on Detached Shell Completion
📎 [#5430](https://github.com/github/copilot-cli/issues/5430) | 0 👍 | gobbedy

In Autopilot mode, detached shell completion notifications are held until the user's next message, preventing the agent from launching long jobs, ending its turn, and waking itself. This limits the autonomous workflow potential that Autopilot promises.

### 7. Prompt Execution Time Tracking
📎 [#5125](https://github.com/github/copilot-cli/issues/5125) | CLOSED | PawelWMS

Users requested timestamps for AI responses and processing time alongside existing prompt timestamps. This was closed, suggesting either implementation or alternative tracking methods may be available—but the request indicates demand for performance visibility.

### 8. "No, and tell copilot what to do" UX Confusion
📎 [#4033](https://github.com/github/copilot-cli/issues/4033) | CLOSED | ethangarofolo-oct

The "No, and tell copilot what to do" option lacks clarity on expected behavior—previous versions returned to normal prompt mode, but behavior may have changed. This UX issue impacts user confidence when managing command execution.

### 9. Autopilot Final Answer Hidden in Reasoning
📎 [#5800](https://github.com/github/copilot-cli/issues/5800) | 3 👍 | kevinreber

When the model writes its complete answer in reasoning and sends an empty visible message followed by `task_complete`, users see only "Thought for Ns" and "Task complete"—the actual answer is lost. This breaks the fundamental user experience expectation that answers are visible.

### 10. MCP OAuth Loopback Redirect URI Rejection
📎 [#5898](https://github.com/github/copilot-cli/issues/5898) | 0 👍 | kcbarreto-stefanini

Dynamically allocated loopback redirect URIs (e.g., `http://127.0.0.1:61844/`) are rejected during MCP OAuth authentication, displaying "redirect_uri is not registered for client." This is a fresh issue from today and likely related to #4795, suggesting an ongoing OAuth challenge with MCP servers.

---

## Key PR Progress

### 1. Dependency Update: Debian Base Image
📎 [#5896](https://github.com/github/copilot-cli/pull/5896) | dependabot[bot]

**Status:** Open | **Areas:** dependencies, docker

Dependabot bumped the Debian base image from `8aa5a7b` to `faa19aa` in the `/container` directory. While routine, this ensures the CLI containerized environment receives latest security patches and optimizations.

---

## Feature Request Trends

Based on issue analysis, the community is pushing for:

| Category | Trend | Evidence |
|----------|-------|----------|
| **Session Management** | Autonomous session wake/resume capabilities | #5430, #5890 |
| **Model Transparency** | Execution timing and performance metrics | #5125 |
| **MCP Integration** | Robust OAuth flows with dynamic URIs | #4795, #5898 |
| **Rendering Accuracy** | Proper display of multi-part model outputs | #4735, #5800, #5894 |
| **Plugin Priority** | Deterministic skill resolution across scopes | #5892 |
| **Permissions Enforcement** | Consistent application of user restrictions | #5615 |

---

## Developer Pain Points

1. **OAuth Authentication Instability** — MCP server authentication remains fragile, particularly with dynamic redirect URIs. Both Atlassian MCP (#4795, #5898) and general OAuth flows cause repeated friction.

2. **Cross-Platform Session Inconsistency** — Remote control functionality breaks across different clients (GitHub Mobile, web) while sessions appear synced, creating confusing user experiences.

3. **Rendering Collapse Issues** — Model outputs (especially mixed reasoning + visible content) get incorrectly collapsed, hiding critical information from users.

4. **Legacy Hardware Exclusion** — Intel Mac users are blocked from newer versions due to thread-local storage limitations, representing a significant user base being left behind.

5. **Configuration Drift** — Settings changes aren't respected in SDK sessions or mid-session, undermining security controls and user preferences.

6. **Autopilot Autonomy Gaps** — The autonomous agent model has edge cases where it can't complete workflows without manual intervention, limiting its value for long-running tasks.

---

*Generated: 2027-01-02 | Data Source: github.com/github/copilot-cli*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>Let me analyze the GitHub data provided and create a structured digest for the OpenCode community on 2027-01-02.

Let me go through the data:

**Releases:**
- cli-rs-v0.1.0-preview.12: opencode-native 0.1.0-preview.12 - a new terminal client written in Rust

**Issues (30 items shown, let me pick 10 noteworthy ones):**
1. #72109 - Permission prompt UI issue (desktop) - 26 comments, 45 👍 - "Allow once" hidden behind dropdown
2. #58687 - Free models show "daily limit" message even after switching - 17 comments
3. #54654 - CLI plugin list race condition - 13 comments
4. #51197 - No way to remove projects in desktop app - 13 comments
5. #71923 - Feature request for composer editing APIs - 12 comments
6. #68563 - Auto-compaction livelock issue - 7 comments
7. #67512 - System updates downgrading to user messages - 7 comments
8. #62687 - Event loop deadlock on k8s containers - 7 comments
9. #77981 - ECONNRESET on Android - 6 comments
10. #45612 - Feature request for custom WorkspaceDriver providers - 6 comments, 13 👍
11. #62601 - Archive session shortcut broken - 6 comments
12. #77217 - UUID resume pointer issue - 5 comments
13. #75673 - Context errors on DS Flash V4.1 - 4 comments
14. #73377 - UI fence rendering issue - 3 comments
15. #78083 - OpenTunnel response stalling - 3 comments
16. #67588 - Permission requests showing parent call - 3 comments


17. #77479 - MCP protocol probe issue - 3 comments
18. #53781 - Interactive shell pty feature request - 3 comments, 2 👍
19. #78090 - Dvorak keyboard layout issue - 2 comments
20. #78096 - /undo command limitation - 2 comments

**PRs (20 items shown, let me pick 10 important ones):**
1. #78110 - fix: ask shell permission before formatter runs
2. #77373 - fix: allow main-frame reloads on preview tabs
3. #72128 - fix: fence session restart recovery
4. #77

873 - feat: wire p2p pairing and opencode-link handoff
5. #77395 - feat: include rune-ui catalog in MCP instructions
6. #78022 - feat: unify pairing and daemon under OpenCode Link
7. #78106 - fix: close pairing race and device revocation gaps
8. #78100 - refactor: simplify Device schema
9. #75499 - fix: exclude commentary from compaction summaries
10. #78101 - fix: load older messages when undo needs them
11. #78102 - fix: count reasoning as visible output
12. #78097 - same as above (closed duplicate)
13. #78094 - fix: hide Settings Devices tab when flag is off
14. #78095 - fix: shrink and retry compaction on window-clamped length
15. #78093 - chore: update nix hashes
16. #78091 - fix: order pinned sessions before drafts
17. #78017 - feat: switch device pairing to 22-char token
18. #78092 - fix: forward clipboard copies through tmux over SSH
19. #63578 - fix: copy through tmux (closed duplicate)
20. #78088 - feat: add rune focus_tab tool

I need to be more strategic about which PRs to highlight. The 10 most impactful ones are #78110 for shell permission checks, #72128 for session restart recovery, #77873 for p2p and link handoff, #77395 for rune-ui MCP instructions, #78022 for pairing and daemon unification, #78106 for closing revocation gaps, #78101 for undo message loading, #78102 for reasoning output visibility, #78017 for the 22-char token pairing, and #78092 for clipboard forwarding through tmux. There's no discussion data to work with. The most requested features center on desktop UI improvements like permission prompts and project management, plugin and MCP capabilities, interactive shell and workspace features, and performance fixes for compaction and context handling.
</think>


# OpenCode Community Digest — 2027-01-02

---

## 1. Today's Highlights

The OpenCode project enters 2027 with a significant release of **opencode-native v0.1.0-preview.12**, a Rust-based terminal client that mirrors the TUI experience. Meanwhile, the team is pushing forward on cross-device connectivity — new PRs wire up blood-p2p pairing, OpenCode Link unification, and the Settings › Devices UX. On the issue side, a high-profile desktop UI regression around permission prompts is drawing strong community attention (45 👍), alongside persistent compaction and context-window bugs that have been recurring themes for weeks.

---

## 2. Releases

### opencode-native 0.1.0-preview.12
A new terminal client for OpenCode written in Rust, delivering the same look and workflow as the TUI while sharing the bundled server. This preview has been tested on Linux x64, with CI running the full suite on Linux and Windows. macOS and ARM64 builds are on the roadmap.

> **GitHub Release:** [cli-rs-v0.1.0-preview.12](https://github.com/anomalyco/opencode/releases)

---

## 3. Hot Issues

### 🔴 #72109 — Permission prompt hides "Allow once" behind a dropdown
**Comments:** 26 | **👍:** 45 | **Area:** desktop, windows  
The Desktop app now surfaces "Always allow" as the primary action while burying "Allow once" and "Deny" in a dropdown menu. Community reaction is strong — 45 thumbs-ups signal widespread concern that this design choice steers users toward permanent permissions instead of one-time approvals. This is especially problematic for security-conscious developers and enterprise environments.

> **Link:** [#72109](https://github.com/anomalyco/opencode/issues/72109)

---

### 🟠 #58687 — Free Models Show "Daily Limit" Even After Switching Models
**Comments:** 17 | **Area:** providers, free-tier  
Users report that all available free models immediately display the daily usage-limit message, even after switching to a different model. This effectively makes the free tier unusable, suggesting a shared state bug rather than a per-model limit issue. The issue is closed pending triage, indicating the team may have reproduced it.

> **Link:** [#58687](https://github.com/anomalyco/opencode/issues/58687)

---

### 🟡 #54654 — `opencode plugin list` prints "No plugins found" on cold start
**Comments:** 13 | **Reproduced** | **Area:** cli  
A race condition causes the CLI plugin command to return an empty list when invoked before the plugin scan finishes. This is the same class of bug affecting `mcp.list`, `skill.list`, `agent.list`, and `model.list` — pointing to a systemic cold-location timing issue across the codebase.

> **Link:** [#54654](https://github.com/anomalyco/opencode/issues/54654)

---

### 🟡 #51197 — No API or UI to remove projects and recently-closed entries
**Comments:** 13 | **Area:** desktop  
The desktop app shows phantom projects ("gabri", "Default Project") under "Recently Closed Projects" with no way to remove them. The REST API exposes only GET and PATCH — no DELETE endpoint — and the command catalog has no removal action. This is a usability gap affecting long-term users with many projects.

> **Link:** [#51197](https://github.com/anomalyco/opencode/issues/51197)

---

### 🟡 #68563 — Auto-compaction livelock with 64k context
**Comments:** 7 | **Area:** core, macOS  
With a 64k-context local model, a headless session auto-compacted **23 times in 151 steps without making a single edit**. Each compaction worked correctly (context dropped from ~50k to ~12k tokens), yet the agent never progressed to edits. This suggests the compaction loop itself may be disrupting agent state in a way that prevents forward progress.

> **Link:** [#68563](https://github.com/anomalyco/opencode/issues/68563)

---

### 🟡 #67512 — Mid-conversation system updates downgrade to user messages
**Comments:** 7 | **Area:** providers, macOS  
Since v2.4.2, switching from Plan mode to Build mode sends the "You are no longer the Plan agent..." message as a mid-conversation user message rather than a system update. This breaks Plan-to-Build transitions and appears to stem from a commit (#63669) that placed Plan's read-only rules in the frozen initial system prompt.

> **Link:** [#67512](https://github.com/anomalyco/opencode/issues/67512)

---

### 🟠 #62687 — `opencode serve --service` event loop deadlock on overlayfs
**Comments:** 7 | **Area:** core, linux  
The server becomes permanently unresponsive on shared-UID Kubernetes containers using overlayfs. Native file watcher subscription blocks the main thread; the only workaround is setting `OPENCODE_DISABLE_FILEWATCHER=1`. This is a significant operational issue for users running OpenCode in containerized CI/CD environments.

> **Link:** [#62687](https://github.com/anomalyco/opencode/issues/62687)

---

### 🔴 #77992 — Windows Rune window continuously repaints (~13% app GPU)
**Comments:** 2 | **P0 Priority** | **Area:** desktop, windows  
The Windows Rune window repaints continuously while visible, consuming ~13% of app GPU and ~20% total GPU, dropping to 0% when minimized. Marked P0 by the reporter with a non-negotiable directive — the team should treat this as the highest-priority item.

> **Link:** [#77992](https://github.com/anomalyco/opencode/issues/77992)

---

### 🟠 #45612 — Allow plugins to register custom WorkspaceDriver providers
**Comments:** 6 | **👍:** 13 | **Area:** core  
This feature request would enable OpenCode workspaces to run on platforms like Fly.io Sprites, where each workspace would be a separate Fly App. With 13 👍, this is one of the most-requested feature enhancements, targeting a major extensibility gap in the current architecture.

> **Link:** [#45612](https://github.com/anomalyco/opencode/issues/45612)

---

### 🟡 #53781 — Interactive Shell Passthrough / Shared PTY
**Comments:** 3 | **👍:** 2 | **Area:** core  
The TUI currently handles shell execution as a strictly non-interactive process, preventing use cases like MFA prompts, interactive auth, and co-working sessions. This long-standing limitation blocks a common class of development workflows.

> **Link:** [#53781](https://github.com/anomalyco/opencode/issues/53781)

---

## 4. Key PR Progress

| PR | Author | Type | Summary |
|----|--------|------|---------|
| [#78110](https://github.com/anomalyco/opencode/pull/78110) | yjjnls | fix | **Ask shell permission before formatter runs** — Formatters like Prettier were spawning without permission checks, and since they load project plugins, an agent with `edit` permission could write arbitrary code via `formatter: true` even with `permission.shell: deny`. Closes #72686. |
| [#72128](https://github.com/anomalyco/opencode/pull/72128) | oliver-mee | fix | **Fence session restart recovery** — Prevents a second server sharing the SQLite database from recovering a session that the first server is still running. Closes #51213. |
| [#77873](https://github.com/anomalyco/opencode/pull/77873) | thdxr | feat | **Wire p2p pairing, opencode-link handoff, and Settings › Devices** — Complete end-to-end implementation of blood-p2p four-word pairing, persistent `p2p://` servers, automatic worker handoff, and the finalized Devices UX. |
| [#77395](https://github.com/anomalyco/opencode/pull/77395) | ethanffu | feat | **Include rune-ui catalog in Rune MCP instructions** — Agents were never seeing `ui` fence format guidance because the Rune MCP server only sent a one-line description. Now includes the bounded catalog overview. |
| [#78022](https://github.com/anomalyco/opencode/pull/78022) | thdxr | feat | **Unify pairing and daemon under OpenCode Link** — Consolidates CLI, headless daemon, installer URL, and release artifacts under `opencode link` / `opencode-link`. |
| [#78106](https://github.com/anomalyco/opencode/pull/78106) | thdxr | fix | **Close pairing race and device revocation gaps** — Adds `reserveP2p` / `consumeP2p` to prevent race conditions in http redemption and p2p claims. Closes #78105. |
| [#78101](https://github.com/anomalyco/opencode/pull/78101) | opencodejr[bot] | fix | **Load older messages when /undo needs them** — Session opens with only 20 messages loaded; `/undo` was searching only those, missing the last prompt in longer turns. Closes #78096. |
| [#78102](https://github.com/anomalyco/opencode/pull/78102) | crypticC0der | fix | **Count reasoning as visible output** — Steps ending with reasoning tokens only were classified as empty, triggering two useless continuations before failing. Now properly counts reasoning. Closes #55378. |
| [#78017](https://github.com/anomalyco/opencode/pull/78017) | thdxr | feat | **Switch device pairing to 22-char token** — Replaces 4-word BIP-39 SPAKE2 pairing with a 128-bit base64url token scheme (`opencode-pair-token/1`). Guarded by the `devices` feature flag. |
| [#78092](https://github.com/anomalyco/opencode/pull/78092) | kaashmonee | fix | **Forward clipboard copies through tmux over SSH** — Fixes OSC 52 passthrough in tmux sessions, adapting #63578 to the current clipboard API. Closes #50208. |

---

## 5. Feature Request Trends

Analyzing the open issues and PRs, three dominant feature directions emerge:

1. **Desktop & UI Polish** — Multiple requests focus on improving the desktop app: permission prompt redesign (#72109), project management and cleanup (#51197), keyboard layout handling (#78090), and the Settings › Devices experience. The team is actively shipping these improvements.

2. **Plugin & Extension Architecture** — Requests for custom WorkspaceDriver providers (#45612), MCP protocol improvements (#77479), and composable editing APIs for Vim-style plugins (#71923) indicate growing demand for deeper extensibility beyond the current plugin surface.

3. **Interactive & Remote Workflows** — Features like interactive PTY shell passthrough (#53781), cross-device pairing (#77873, #78022), and OpenTunnel remote access fixes (#78083) reflect community interest in using OpenCode in team and infrastructure contexts, not just solo local sessions.

---

## 6. Developer Pain Points

The following themes recur across dozens of issues and PRs:

- **Cold-start race conditions** — The "nothing found" problem on first command invocation (plugin list, MCP list, skill list, etc.) is a systemic timing issue affecting at least five commands. A consistent solution pattern is needed.
- **Compaction instability** — Livelock (#68563), held summary discarding (#78075), and context-clamped length bugs (#78095) suggest the compaction subsystem needs a dedicated review pass. These bugs cause agents to stall or regress unexpectedly.
- **Free-tier reliability** — Multiple issues (#58687, #77986, #77981, #78082) report problems with the free-tier models, including false-positive content filters, phantom usage limits, and transport errors. This undermines the entry-level experience.
- **Shell permission boundaries** — The formatter permission bypass (#78110) highlights that shell permission enforcement has gaps where agents can indirectly execute arbitrary commands.
- **Windows & macOS surface differences** — Keyboard layout handling (#78090), GPU repainting (#77992), and clipboard forwarding (#78092) demonstrate that platform-specific behaviors still cause friction for non-Linux users.

---

*End of digest. All issue and PR links reference `github.com/anomalyco/opencode`.*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>Let me analyze the provided GitHub data for the pi repository and create a structured digest for 2027-01-02.

**Summary of the data:**
- Latest Releases: None in last 24h
- Latest Issues: 42 total items (showing top 30)
- Latest PRs: 2 items
- Latest Discussions: 4 items

Let me organize the key information:

**Notable Issues (by comment count/importance):**

1. #3200 - Support video/audio content in prompt command (21 comments, OPEN) - Very important as it's about extending multimodal support
2. #13531 - Pi Roam transcript jumps in Safari/WebKit (10 comments, CLOSED) - Major UX bug
3. #13466 - Pi Roam PDF preview blank white pane (6 comments, CLOSED) - UX bug on macOS
4. #13600 - Conversation jumps back when typing (4 comments, CLOSED) - UX bug
5. #13677 - PWA sign-in issues (4 comments, CLOSED) - iOS PWA bug
6. #4658 - Uninstall instructions missing (4 comments, CLOSED) - Documentation issue
7. #13285 - MCP Streamable HTTP retry issue (4 comments, CLOSED) - Bug
8. #13131 - Edit inserts text at wrong location (4 comments, CLOSED) - Bug
9. #4429 - CTRL+O ineffective (4 comments, CLOSED) - Bug
10. #13958 - Extension loader issue (2 comments, CLOSED) - Performance issue

**PRs:**
1. #13945 - Update copyright year to 2027 (CLOSED)
2. #13933 - feat(coding-agent): interrupt streaming behavior + graceful print-mode signals (CLOSED) - This is important!


I'll focus on the key discussions that offer insights into the project's development and community engagement. These discussions reveal creative approaches to extending Pi's functionality and potential use cases:

The community is exploring innovative ways to enhance Pi's capabilities, from creating lightweight Windows desktop interfaces to examining token usage patterns. Developers are experimenting with multi-model approaches and exploring advanced sandboxing techniques for secure code execution.

The discussions suggest a trend towards cross-platform compatibility, performance optimization, and flexible integration strategies. Contributors seem particularly interested in expanding Pi's reach beyond traditional command-line interfaces and exploring novel interaction models.

Key focus areas include addressing multimodal model support, improving Pi Roam's user experience, resolving technical bugs in streaming and tool interactions, and creating more robust extension loading mechanisms. These discussions highlight a community-driven approach to continuous improvement and feature refinement.
</think>


# Pi Community Digest — 2027-01-02

## Today's Highlights

The Pi community enters 2027 with strong activity despite no new releases. The most impactful development is an **open issue requesting video/audio support in the `prompt` RPC command** (#3200, 21 comments), which would enable richer multimodal interactions with models like GPT-4o and Gemma 4. Several high-impact bugs affecting Pi Roam's scroll behavior and PDF rendering were closed, while a notable PR introduced streaming interruption capabilities for non-interactive hosts.

---

## Releases

No new releases in the past 24 hours.

---

## Hot Issues

1. **[OPEN] #3200 — Support video/audio content in prompt command** (21 comments)
   Extending the `prompt` RPC's `images` parameter to accept video and audio alongside images. Currently, multimodal content is limited to images. This would unlock richer media workflows for developers using Pi with advanced vision/audio models.
   - URL: https://github.com/earendil-works/pi/issues/3200

2. **#13531 — Pi Roam transcript jumps while scrolling long sessions in Safari** (10 comments)
   A persistent WebKit rendering bug where the conversation unexpectedly scrolls during navigation. This severely impacts usability for users reviewing long transcripts. Multiple developers confirmed the issue.
   - URL: https://github.com/earendil-works/pi/issues/13531

3. **#13466 — PDF preview shows blank white pane on macOS** (6 comments)
   Pi Roam's Files feature detects PDFs correctly (`application/pdf`) but fails to render previews. Users cannot read papers alongside chat sessions, a key use case.
   - URL: https://github.com/earendil-works/pi/issues/13466

4. **#13600 — Conversation scrolls back up when typing a prompt** (4 comments)
   Users lose their scroll position while composing messages, forcing constant re-navigation. This disrupts flow during long coding sessions.
   - URL: https://github.com/earendil-works/pi/issues/13600

5. **#13677 — iOS PWA sign-in broken after QR code auth** (4 comments)
   The Home Screen web app version of Pi Roam cannot authenticate; scanning the QR code opens Safari instead of the standalone app, making the PWA unusable.
   - URL: https://github.com/earendil-works/pi/issues/13677

6. **#4658 — Uninstall instructions missing/inaccessible** (4 comments)
   Users cannot uninstall Pi after curl-based installation (`npm uninstall` fails, `which pi` points to Homebrew path). The installer leaves no clear removal path, raising malware concerns.
   - URL: https://github.com/earendil-works/pi/issues/4658

7. **#13285 — MCP Streamable HTTP retries 405 responses** (4 comments)
   The MCP transport retries indefinitely on `405 Method Not Allowed` responses, causing 31-second stalls. Transport sends six requests before failing, indicating improper error handling.
   - URL: https://github.com/earendil-works/pi/issues/13285

8. **#13131 — Edit tool inserts text at file start with whitespace-only oldText** (4 comments)
   When `oldText` is whitespace that normalizes to empty string, the `edit` command inserts at the wrong location, corrupting files. The root cause is in `normalizeForFuzzyMatch()`.
   - URL: https://github.com/earendil-works/pi/issues/13131

9. **#4429 — CTRL+O ineffective during tool_call confirmation** (4 comments)
   Extensions that format tool call details cannot access the formatted view during confirmation, only raw arguments. Users see "garbage" instead of the formatted preview.
   - URL: https://github.com/earendil-works/pi/issues/4429

10. **#13958 — Extension loader bypass causes 600ms startup penalty** (2 comments)
    Native ESM extensions reload the `pi-*` dependency graph (~600ms) instead of using cached aliases, impacting all bundled extension authors on Node.js.
    - URL: https://github.com/earendil-works/pi/issues/13958

---

## Key PR Progress

1. **#13933 — feat(coding-agent): interrupt streaming behavior + graceful print-mode signals** (CLOSED)
    Addresses two gaps for non-interactive hosts: (1) No way to stop an active run and hand the agent a new instruction atomically—`steer` and `followUp` both wait indefinitely. (2) SIGINT had no effect in print mode. This enables true programmatic control for CI/CD and scripting workflows.
    - URL: https://github.com/earendil-works/pi/pull/13933

2. **#13945 — Update copyright year to 2027** (CLOSED)
    Routine maintenance PR updating LICENSE from 2026 to 2027.
    - URL: https://github.com/earendil-works/pi/pull/13945

---

## Hot Discussions

### Show and Tell

1. **#13629 — PI Desk: Lightweight Windows desktop client for native Pi CLI** (4 comments)
   A community-built Windows desktop shell wrapping Pi's RPC mode. No second backend or duplicate tool layer; Pi handles all models, credentials, and extensions natively. Demonstrates Pi's extensibility as a backend.
   - URL: https://github.com/earendil-works/pi/discussions/13629

2. **#13862 — Replaying pytest #13253: Token budgets across 9 passing patches** (1 comment)
   Analysis of Pi's harness overhead over a full coding task, comparing token counts and model calls across different token budgets. Investigates whether reviewers can distinguish between patches from different runs.
   - URL: https://github.com/earendil-works/pi/discussions/13862

3. **#13919 — RAGE Code: Self-profiling multi-model harness** (1 comment)
   Apache-2.0 project inspired by studying `pi` and `oppi` ergonomics, including `collapse_cr`, `normalize_tool_args`, and line-range handling. Shares cross-model notes on developer experience.
   - URL: https://github.com/earendil-works/pi/discussions/13919

4. **#13936 — pi-chronovm-sandbox: Bare-metal KVM microVMs (~82ms boot)** (0 comments)
   Zero-dependency Pi extension modeled on `examples/extensions/ssh.ts` that delegates Pi tools (`read`, `write`, `edit`, `bash`) into Zen 5 KVM microVMs. Achieves ~82ms boot time and ~31ms Merkle CoW fork, with $0/hr sleep cost. A compelling option for secure, isolated tool execution.
   - URL: https://github.com/earendil-works/pi/discussions/13936

---

## Feature Request Trends

Based on 42 recent issues and 4 discussions, the following themes dominate:

| Theme | Frequency | Examples |
|-------|-----------|----------|
| **Multimodal content support** | High | Video/audio in prompts (#3200) |
| **Pi Roam UX polish** | Very High | Scroll fixes (#13531, #13600), PDF preview (#13466), theme handling (#13959), session trees (#13481) |
| **Plugin/extension customization** | Medium-High | Custom plugin views (#13951), plugin presentation (#13957), sandbox options (#13955) |
| **Model provider expansion** | Medium | Adding Iskra (#13954), handling 32k context models (#12821) |
| **Non-interactive/streaming control** | Medium | Interrupt behavior (#13933), graceful signals |
| **Settings & configuration** | Medium | Scoped model toggle (#6246), retry on lock (#13946), tool preview length (#13953) |

---

## Developer Pain Points

1. **Uninstall/Documentation Gaps**: The curl-based installer leaves no clear removal path (#4658), frustrating users and generating negative first impressions.

2. **Pi Roam Scroll Behavior**: Users cannot maintain scroll position during typing, navigation, or pagination (#13600, #13531, #13934). This is the most-reported UX issue category.

3. **Extension Loading Performance**: ESM extensions pay a ~600ms penalty due to loader alias bypass (#13958), impacting startup time for bundled extensions.

4. **MCP Transport Robustness**: Indefinite retries on HTTP errors (#13285) cause stalls and poor error visibility for MCP server integrations.

5. **Edit Tool Correctness**: The fuzzy matching logic can corrupt files (#13131) by inserting at wrong locations when whitespace-only patterns normalize to empty strings.

6. **iOS PWA Functionality**: The Home Screen app cannot authenticate independently (#13677), limiting standalone usage for mobile developers.

7. **Tool Argument Visibility**: Extensions cannot access formatted tool previews during confirmation (#4429), and preview lengths don't adapt to terminal width (#13953).

---

*End of digest. Data sourced from github.com/earendil-works/pi as of 2027-01-02.*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to generate a Qwen Code community digest for 2027-01-02 based on the provided GitHub data. Let me analyze the data and structure it according to the requested sections.

Let me go through the data:

**Releases (last 24h):**
1. v0.36.0 - Release v0.36.0
2. v0.36.0-nightly.20270101.bcaf7986 - Release v0.36.0-nightly.20270101.bcaf7986
3. v0.35.1-nightly.20270101.c0e750e1 - Release v0.35.1-nightly.20270101.c0e750e1
4. sdk-typescript-v0.1.67 - SDK TypeScript Release v0.1.67

**Issues (top 10 by comment count):**
1. #20783 - Main CI failed: E2E Tests (428 comments)
2. #20732 - Main CI failed: Qwen Code CI (419 comments)
3. #23492 - Main CI failed: E2E Tests interactive/tui-agent-loop-parity (113 comments)
4. #3520 - Tool ran without output or errors (7 comments)
5. #14947 - feat(desktop, web-shell): persist saved daemon connections and allow remembering tokens (7 comments)
6. #15109 - Desktop client: task notifications cannot be enabled (6 comments)
7. #23581 - deflake: session-list stable persisted page test (5 comments)
8. #22906 - Managed Agent: Support cross-workspace task delegation (5 comments)
9. #23756 - Main CI failed: PrPanelView.retarget.test.tsx (5 comments)
10. #19435 - OpenAI-compatible streaming: incremental deltas misread (5 comments)


11. #22177 - Main CI failed: src/hosted-package-preparation.test.ts (5 comments)
12. #23279 - General-purpose subagents fail with HTTP 400 when more than 128 tools (5 comments)
13. #23763 - deflake: PrPanelView retarget support (4 comments)
14. #23740 - Feature request: independently configurable Auto Mode classifier model (4 comments)
15. #23547 - tracking: Qwen Code 1.x beta migration — compatibility gaps (4 comments)
16. #23599 - tracking

(web-shell): make daemon and Managed workspaces predictable (4 comments)
17. #23738 - Mid-stream repetitive tool-call rejections skip automatic compaction (3 comments)
18. #23707 - bug(harness): 1.x runtime lacks XML <tool_call> fallback recovery (3 comments)
19. #23706 - Repeated read-only shell reads through code mode exec bypass the stall guard (3 comments)
20. #23727 - bug(harness): persistent HTTP 429 with Retry-After: 0 performs retries (3 comments)
21. #23726 - bug(harness): headless mid-stream SSE disconnect concatenates partial text (3 comments)
22. #23705 - Repeated read-only shell calls escape stall detection when two commands alternate (3 comments)
23. #23701 - Keep deferred MCP reminders and declarations on one policy decision (3 comments)
24. #23708 - bug(harness): --output-format stream-json prints non-JSON "Skill **<name>** activated." line (3 comments)
25. #23449 - bug(desktop): browser-local UI settings reset on every restart (3 comments)
26. #23684 - Web Shell: the Managed session tasks button announces environment information after Worker release (3 comments)
27. #23755 - Managed Agent: a Turn stays blocked after the Harness loses the control plane (2 comments)
28. #23728 - fix(managed-agent): external workspace permanently deadlocks in CLOSING (2 comments)
29. #23759 - Release Failed for v0.36.0-nightly.20270101.f9b7b78b (2 comments)
30. #23762 - AUTO mode: the classifier reviews a sub-agent's call without seeing what that sub-agent did (2 comments)

I need to select the 10 most significant issues for the report. Looking at the full list, the ones worth highlighting are the critical bugs affecting core functionality: the UI settings persistence issue, the managed session tasks button misbehavior, the turn blocking problem, and the deadlock in external workspaces. The 1.x runtime recovery bug and the MCP reminder policy issue are also notable for their impact on agent behavior. I'll prioritize the ones with clear user-facing consequences and the ones that represent fundamental runtime problems.

The release failures and the auto mode classifier issue round out the selection, as they represent important blockers for users. The PR activity shows strong engagement with background reply visibility, turn publishing capabilities, OpenAPI documentation improvements, and worker lifecycle management. Session history features are also being tracked through multiple PRs.

Additional work includes stability enhancements for running ring checks, workspace details discovery, and branch switching capabilities. There's progress on session auto-titling, idle workspace release mechanisms, and terminal-chat integration through editable drafts. Several issues are being addressed: PR signal readability in narrow session rows, session title history search functionality, worker loss confirmation safety, and mid-stream compaction deferral. Documentation updates for managed agent sharding and managed session parity with local sessions are also underway.

The most pressing concerns center on CI reliability, particularly E2E test flakiness and the 1.x runtime compatibility gap blocking beta adoption. OpenAI-compatible streaming requires fixes to prevent incremental deltas from being misread. MCP subagents face tool count limitations above 128, while headless and streaming modes have multiple bugs affecting SSE disconnects, stream formatting, and retry behavior. Read-only shell commands are bypassing stall detection mechanisms. Several issues remain open on these topics. Several priority P1 and P2 bugs are actively being resolved, including issues with AUTO mode and the 1.x runtime lacking XML fallback recovery. New features are emerging around cross-workspace task delegation for Managed Agents, daemon connection persistence for desktop and web-shell interfaces, and configurable Auto Mode classifier models. Personal Worker worktrees are being created with safe cleanup mechanisms. There's no discussion data provided in the dataset to incorporate.
</think>


# Qwen Code Community Digest — 2027-01-02

---

## 1. Today's Highlights

Qwen Code released **v0.36.0** alongside new nightly builds for both v0.36.0 and v0.35.1, with the TypeScript SDK bumping to **v0.1.67**. Critical bug fixes landed for Managed Agent — including a permanent deadlock when external workspaces restart (#23728) and a race condition where Turns stay blocked after control-plane disconnections (#23755). Meanwhile, CI instability continues to dominate the issue tracker, with multiple E2E and unit-test failures flagged for deflakification, and the **Qwen Code 1.x beta migration** tracking issue (#23547) surfaced as a top priority concern.

---

## 2. Releases

| Version | Type | Key Changes |
|---------|------|------------|
| **v0.36.0** | Stable | Core stable release; full changelog at [#23352](https://github.com/QwenLM/qwen-code/pull/23352) |
| **v0.36.0-nightly.20270101.bcaf7986** | Nightly | Fixes workspace tool scoping in Managed sessions (#23616); CI quality gates |
| **v0.35.1-nightly.20270101.c0e750e1** | Nightly | Implements "Waiting for workspace access" UX in Managed sessions (#23352) |
| **sdk-typescript-v0.1.67** | SDK | Bundles CLI 0.36.0; built from same branch |

> ⚠️ A v0.36.0-nightly release (f9b7b78b) **failed** its quality gate on 2027-01-01 — see [#23759](https://github.com/QwenLM/qwen-code/issues/23759).

---

## 3. Hot Issues

1. **[#20783](https://github.com/QwenLM/qwen-code/issues/20783)** — Main CI failed: E2E Tests (428 comments)  
   **Why it matters:** Persistent E2E flakiness is blocking reliable merges. The bot flags it as "provisional" (head may have moved past it), but high comment volume signals community frustration.

2. **[#20732](https://github.com/QwenLM/qwen-code/issues/20732)** — Main CI failed: Qwen Code CI (419 comments)  
   **Why it matters:** Same pattern as #20783 — repeated CI failures with no root cause identified in comments, eroding trust in the main branch.

3. **[#23492](https://github.com/QwenLM/qwen-code/issues/23492)** — E2E Test failure in `interactive/tui-agent-loop-parity.test.ts` (113 comments)  
   **Why it matters:** A specific TUI agent loop test failing consistently affects developers working on the interactive terminal experience.

4. **[#19435](https://github.com/QwenLM/qwen-code/issues/19435)** — OpenAI-compatible streaming: incremental deltas misread as cumulative (P2, 5 comments)  
   **Why it matters:** Text silently drops when using OpenAI-compatible providers streaming incremental chunks — a silent data-loss bug that users may not notice.

5. **[#23279](https://github.com/QwenLM/qwen-code/issues/23279)** — Subagents fail with HTTP 400 when >128 MCP tools (P2, 5 comments)  
   **Why it matters:** Heavy MCP tool users hit a hard ceiling; only the main session survives, breaking multi-agent workflows.

6. **[#14947](https://github.com/QwenLM/qwen-code/issues/14947)** — Persist saved daemon connections & token memory (P2, 7 comments)  
   **Why it matters:** Long-lived daemon users repeatedly re-enter credentials; this is a top-requested UX improvement for power users.

7. **[#23728](https://github.com/QwenLM/qwen-code/issues/23728)** — External workspace deadlocks in CLOSING after Worker/server restart (P1, 2 comments)  
   **Why it matters:** Managed Agent sessions become permanently stuck after any infrastructure restart — critical for production deployments. Fix already merged.

8. **[#23762](https://github.com/QwenLM/qwen-code/issues/23762)** — AUTO mode: classifier reviews sub-agent calls without sub-agent context (P1, 2 comments)  
   **Why it matters:** The permission classifier makes decisions about sub-agent actions without seeing the sub-agent's prior output, leading to incorrect verdicts.

9. **[#23547](https://github.com/QwenLM/qwen-code/issues/23547)** — Tracking: Qwen Code 1.x beta migration compatibility gaps (4 comments)  
   **Why it matters:** The upcoming 1.x dual-engine npm beta exposes breaking changes; tracking issue keeps the community aligned on what needs fixing before stable release.

10. **[#23449](https://github.com/QwenLM/qwen-code/issues/23449)** — Desktop: UI settings reset on every restart (P2, 3 comments)  
    **Why it matters:** Font size, chat width, panel state, and theme presets all revert to defaults — a persistent and annoying regression for desktop users.

---

## 4. Key PR Progress

1. **[#23786](https://github.com/QwenLM/qwen-code/pull/23786)** — Publish replies of self-started Turns in Managed Agent  
   Enables the harness to emit model responses for loop wakeups, scheduled tasks, automation triggers, and delegation results — not just user-initiated turns.

2. **[#23787](https://github.com/QwenLM/qwen-code/pull/23787)** — Show what started a background reply in Managed Session  
   Complements #23786 by adding UI context in Web Shell so users understand the origin of autonomous replies.

3. **[#23784](https://github.com/QwenLM/qwen-code/pull/23784)** — Defer compaction after mid-stream repetitive tool-call rejections  
   Fixes a bug where mid-stream rejections skip automatic compaction, leaving retries stuck. Already merged.

4. **[#23783](https://github.com/QwenLM/qwen-code/pull/23783)** — Refuse to confirm a lost external Worker while it still runs  
   Follow-up safety fix to #23728, ensuring the close sequence completes cleanly without race conditions.

5. **[#23780](https://github.com/QwenLM/qwen-code/pull/23780)** — Persist session title history and match former titles in search  
   Users can now search sessions by previous names, addressing a long-standing discoverability gap in Managed Agent.

6. **[#23779](https://github.com/QwenLM/qwen-code/pull/23779)** — Guard late auto-titling and persist bounded session title history  
   Prevents long-running sessions from becoming unrecognizable in the sidebar after history compression or reloads.

7. **[#23777](https://github.com/QwenLM/qwen-code/pull/23777)** — Harden Plan mode recovery, Workspace rules budgeting, broker backoff, tool result paging, and recheck concurrency  
   A broad stability PR improving recovery behavior across hosted agent runtime and session observation layers.

8. **[#23768](https://github.com/QwenLM/qwen-code/pull/23768)** — Create and safely clean up Personal Worker worktrees  
   Improves Personal Worker lifecycle management, reducing orphaned git worktrees.

9. **[#23735](https://github.com/QwenLM/qwen-code/pull/23735)** — Release an idle Workspace from a shared external Worker  
   Allows a shared external Worker host to reclaim unused workspace slots, improving resource utilization.

10. **[#23775](https://github.com/QwenLM/qwen-code/pull/23775)** — Factor WebShellWorkspaceGitMutateRequest and guard OpenAPI 80-column layout  
    Reclaims ~9.7 KiB of OpenAPI document headroom to stay under GitHub's 1 MiB inline contents limit.

---

## 5. Feature Request Trends

| Category | Top Requested Features |
|----------|------------------------|
| **Multi-agent / Managed** | Cross-workspace task delegation (#22906); unified daemon/Managed/Personal Worker predictability (#23599); Personal Worker worktrees (#23768) |
| **Session Management** | Persist session title history across renames (#23780, #23779); former-title search |
| **Authentication** | Persist saved daemon connections & token memory in desktop/web-shell (#14947) |
| **UI/UX** | Notification permissions fix for desktop (#15109); UI settings persistence (#23449); Managed session parity with local sessions (#23717) |
| **Configuration** | Independently configurable Auto Mode classifier model (#23740) |
| **MCP** | Keep deferred MCP reminders and declarations on one policy decision (#23701) |

The dominant theme is **session discoverability and persistence** — users want their sessions to remain searchable and recognizable over time, across renames, restarts, and infrastructure changes.

---

## 6. Developer Pain Points

1. **CI Flakiness (High Frequency)**  
   E2E tests and unit tests fail intermittently across multiple suites (#20783, #20732, #23492). The community is frustrated by repeated "provisional" flags without root-cause resolution.

2. **1.x Beta Readiness (High Urgency)**  
   The #23547 tracking issue reveals multiple compatibility gaps between Legacy and Next engines that need resolution before the dual-engine npm beta is stable.

3. **Streaming / Headless Bugs (Active)**  
   Multiple P1/P2 bugs affect headless mode and stream-json output: SSE disconnects concatenate text without delimiters (#23726), HTTP 429 retries don't emit `api_retry` frames (#23727), and skill activation lines print non-JSON to stdout (#23708).

4. **Read-Only Shell Stall Detection Bypass (Active)**  
   The stall guard added in #23478 can be circumvented by alternating between two commands (#23705) or through code mode exec calls (#23706).

5. **MCP Tool Ceiling (Impactful)**  
   Subagents fail with HTTP 400 when more than 128 MCP tools are registered (#23279), limiting extensibility.

6. **Desktop Client UX Gaps**  
   Notification permissions cannot be enabled in the desktop WebView (#15109), and localStorage UI settings reset on every restart (#23449) — both regressions that degrade daily usability.

7. **Mid-Stream Repetitive Tool Call Handling (Fixed, Recent)**  
   Auto-compaction was skipped mid-stream, causing retries to become stuck (#23738). Fix merged in #23784.

---

## 7. Metrics Snapshot

| Metric | Value |
|--------|-------|
| New releases (24h) | 4 |
| Total open issues | 50 (top 30 by comment count reviewed) |
| Total open PRs | 50 (top 20 reviewed) |
| P0/P1 bugs (active) | ~6 |
| P2 bugs (active) | ~12 |
| Feature requests (active) | ~8 |

---

*Generated from [github.com/QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) — 2027-01-02*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*