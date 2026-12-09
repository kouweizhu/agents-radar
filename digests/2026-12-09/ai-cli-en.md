# AI CLI Tools Community Digest 2026-12-09

> Generated: 2026-12-09 07:03 UTC | Tools covered: 7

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

<think>The user wants me to generate a cross-tool comparison report synthesizing the community digests I've already created for all six AI CLI tools. Let me analyze the data from each digest and create a comprehensive comparison report.

Let me review the key metrics from each tool:

1. **Claude Code** - github.com/anthropics/claude-code
   - Issues: 50 total, 30 analyzed
   - PRs: 2 analyzed
   - Releases: v2.1.340 (enterprise features, lockedEffortLevel, Google sign-in for Vertex AI)
   - Discussions: Not explicitly listed

2. **OpenAI Codex** - github.com/openai/codex
   - Issues: 50 total, 30 analyzed
   - PRs: ~20+ analyzed
   - Releases: v0.175.0 (exec --cloud), v0.176/177 alpha
   - Discussions: Active (Q&A, Ideas, Show and Tell)

3. **Gemini CLI** - github.com/google-gemini/gemini-cli
   - Issues: 50 total, 30 analyzed
   - PRs: 40 total, 20 analyzed
   - Releases: v0.74.0-preview.0, v0.73.0
   - Discussions: Not explicitly listed

4. **GitHub Copilot CLI** - github.com/github/copilot-cli
   - Issues: 50 total, 30 analyzed
   - PRs: 2 active
   - Releases: v1.0.124-0 through v1.0.124-3 (rapid micro-releases)
   - Discussions: Not explicitly listed

5. **OpenCode** - github.com/anomalyco/opencode
   - Issues: 24 total
   - PRs: 13 total (5 open, 8 closed)
   - Releases: v2.5.0 (MCP connection pooling), opencode-native v0.1.0-preview.3
   - Discussions: Active (Ideas, Q&A, Show and Tell)

6. **Qwen Code** - github.com/QwenLM/qwen-code
   - Issues: ~30+ analyzed
   - PRs: ~20 analyzed
   - Releases: v0.29.7 (Hosted Hook chunking, remote Docker)
   - Discussions: Not explicitly listed

7. **Pi** - github.com/earendil-works/pi
   - Issues: 24 total (21 closed today)
   - PRs: 13 total (2 open)
   - Releases: None today
   - Discussions: Active (Ideas, Show and Tell)

Now I'll structure a cross-tool comparison report covering ecosystem overview, activity metrics across all tools, shared priorities emerging from the data, areas where each tool differentiates, relative community engagement levels, and key industry trends shaping the space.

I should organize this clearly for technical audiences who need to make decisions about which tools to adopt or invest in.
</think>


# Cross-Tool Ecosystem Comparison Report

**Date:** December 9, 2026
**Scope:** Claude Code · OpenAI Codex · Gemini CLI · GitHub Copilot CLI · OpenCode · Qwen Code · Pi

---

## 1. Ecosystem Overview

The AI CLI tools landscape on December 9, 2026 reflects a mature but rapidly evolving market segment. All six major tools are actively iterating on multi-agent orchestration, MCP ecosystem expansion, and session state management—core capabilities that define next-generation developer tooling. Enterprise features (admin controls, SSO integration, organization-wide policies) are now table stakes across Claude Code, Codex, and Copilot CLI, while OpenCode, Gemini CLI, Qwen Code, and Pi target power users and self-hosted deployments with stronger emphasis on extensibility and local execution. The community is coalescing around shared technical challenges—loop detection, context window management, MCP security hardening, and cross-platform reliability—that transcend vendor boundaries.

---

## 2. Activity Comparison

| Tool | Issues (total / new today) | PRs (open / closed today) | Discussions | Releases (24h) | Release Cadence |
|------|--------------------------|--------------------------|-------------|----------------|-----------------|
| **Claude Code** | 50 / ~6 | 2 / 0 | N/A* | v2.1.340 | Bi-weekly stable |
| **OpenAI Codex** | 50 / ~8 | 20 / 5 | Active (Ideas, Q&A, Show & Tell) | v0.175.0 + v0.176–177 alpha | Weekly stable + rolling alpha |
| **Gemini CLI** | 50 / ~4 | 7 / 13 | N/A* | v0.74.0-preview.0, v0.73.0 | Weekly preview + nightly |
| **GitHub Copilot CLI** | 50 / ~4 | 2 / 0 | N/A* | v1.0.124-0 through -3 | Micro-releases (4 in 24h) |
| **OpenCode** | 24 / ~10 | 5 / 8 | Active (Ideas, Q&A, Show & Tell) | v2.5.0, opencode-native v0.1.0-preview.3 | Bi-weekly |
| **Qwen Code** | ~30 / ~5 | 20+ / 10+ | N/A* | v0.29.7 | Weekly stable |
| **Pi** | 24 / 8 | 2 / 8 | Active (Ideas, Show & Tell) | None | Sporadic |

*These repositories do not use Discussions as a community channel. Claude Code, Gemini CLI, Copilot CLI, and Qwen Code route community discussion through GitHub Issues and external forums rather than Discussions.

**Key observations:**

- **Highest velocity:** GitHub Copilot CLI (4 micro-releases in 24h), OpenAI Codex (20+ PRs merged today), Gemini CLI (20 PRs reviewed)
- **Most discussion-heavy:** OpenAI Codex, OpenCode, and Pi maintain active Discussions forums beyond Issues—this is the primary feedback channel for these tools
- **Fastest issue closure:** Pi closed 21 of 24 issues today, indicating high triage responsiveness
- **Slowest resolution:** Claude Code's MCP server process leak (#30408) has been open since June with 78 comments and no resolution; OpenAI Codex's similar issue (#30408) also dates to June

---

## 3. Shared Feature Directions

The following capability requirements appear across three or more tool communities, representing genuine ecosystem-wide needs rather than isolated requests:

### A. Loop Detection and Guardrails
| Tool | Issue | Details |
|------|-------|---------|
| Claude Code | #114161 | Adaptive thinking never triggers across 108 requests |
| OpenCode | #45442 | Subagent issued 364 identical tool calls in 50 minutes |
| OpenCode | #68563 | Auto-compaction livelock with 23 compactions, 0 edits |
| Gemini CLI | #21409 | Generalist agent hangs indefinitely on folder creation |
| Pi | #12935 | Length stop below maxTokens settles as done instead of retrying |

**Common need:** Per-session and per-subagent step budgets, automatic loop detection with configurable thresholds, and recovery strategies for recoverable-length terminations.

### B. MCP Ecosystem Expansion and Security
| Tool | Issue | Details |
|------|-------|---------|
| Claude Code | #98256 | MCP elicitation auto-declined in VSCode |
| OpenAI Codex | #3772 | Authenticated MCP registry reads for enterprises |
| OpenAI Codex | #19414 (Copilot) | MCP approval gate bypass via subagent definitions |
| OpenCode | #40993 | Agent Plugins standard support (now merged) |
| Gemini CLI | #19873 | Zero-dependency OS sandboxing via model's bash affinity |
| Qwen Code | #19510 | Wildcard exclusion disabling built-in MCP servers |

**Common need:** Standardized plugin packaging, authenticated registry access, per-server connection pooling (OpenCode v2.5.0 already addressed this), OAuth token lifecycle safety, and host allowlists for MCP auth.

### C. Session State and Context Management
| Tool | Issue | Details |
|------|-------|---------|
| Claude Code | #108942 | `/compact` hides earlier chat history |
| OpenAI Codex | #61655 | Cloud workspaces resolve stale Git HEAD |
| Gemini CLI | #22745 | AST-aware file operations to reduce context bloat |
| OpenCode | #19232 | Hosted Turns dispatch backlog leak |
| Pi | #12928 | Auto-compaction fails after switching to smaller-context model |
| Qwen Code | #19580 | Hosted Sessions fail on mass reopen |

**Common need:** Multi-turn context compaction with model-awareness, session state export/import, subagent lifecycle isolation, and resume-from-snapshot reliability.

### D. Multi-Agent Orchestration
| Tool | Issue | Details |
|------|-------|---------|
| OpenAI Codex | #64264 | Keeping long-running conversations on track |
| OpenAI Codex | #64787 | `/handover` command for context transfer |
| Pi | #12906 | Durable multi-agent cluster on pi-durable |
| OpenCode | #45278 | Payment declined—impacts subscription reliability |
| Claude Code | #115696 | Shared repo-level context across Projects |
| Claude Code | #98220 | `skillOverrides` to disable plugin skills |

**Common need:** Explicit context handover, shared project-level context boundaries, per-agent resource isolation, and hierarchical task decomposition.

### E. Platform-Specific Reliability
| Platform | Affected Tools | Issues |
|----------|---------------|--------|
| Windows | Claude Code, OpenAI Codex, Copilot CLI, Qwen Code, OpenCode | Sandbox exit codes, long path handling, renderer freezes, Credential Manager flooding |
| macOS | Claude Code, Gemini CLI, OpenAI Codex | GUI app SIGABRT in sandbox, iOS message delivery |
| Linux/Wayland | Claude Code, Gemini CLI | Browser subagent fails, permission dialog rendering |
| Linux/WSL | OpenAI Codex, Copilot CLI | SSH config ownership checks, PATH resolution |

**Common need:** Platform-specific sandbox configuration, graceful degradation on unsupported features, and consistent filesystem rule definitions.

---

## 4. Differentiation Analysis

### Claude Code (Anthropic)
- **Target:** Enterprise teams using Claude via Vertex AI; developers who prioritize reasoning quality over raw speed
- **Technical focus:** Admin policy controls (`lockedEffortLevel`), Google SSO for managed deployments, VSCode extension depth, Project-level shared context
- **Differentiation:** Strongest enterprise admin controls; best integration with Anthropic's model suite and Vertex AI ecosystem
- **Weakness:** MCP ecosystem lags Codex; VSCode-only focus excludes terminal-first users; critical bugs (iOS regression, PowerPoint data loss) have multi-month resolution times

### OpenAI Codex (OpenAI)
- **Target:** Developers embedded in the OpenAI/ChatGPT ecosystem; users who prioritize speed and broad model support
- **Technical focus:** Cloud execution (`exec --cloud`), MCP registry with authentication, TUI polish, Vim mode, cross-platform clipboard
- **Differentiation:** Most active community discussions; broadest MCP server catalog; strongest CLI-first UX evolution; rapid alpha/beta cadence
- **Weakness:** MCP process leak unresolved since June; rate-limiting false positives affecting Pro users; subscription management bugs undermine trust

### Gemini CLI (Google)
- **Target:** Developers in the Google Cloud ecosystem; local-model enthusiasts (llama.cpp support); extensibility-focused users
- **Technical focus:** Per-tool-call timeouts, MCP OAuth security, abort signal propagation, skill utilization, sandbox hardening
- **Differentiation:** Strongest local/external model support; most flexible sandbox configuration; fastest PR closure rate (20 PRs reviewed today)
- **Weakness:** Desktop app stability issues; generalist agent reliability; subagent context reporting gaps

### GitHub Copilot CLI (GitHub/Microsoft)
- **Target:** GitHub users already in the Copilot ecosystem; developers prioritizing VS Code integration over raw CLI power
- **Technical focus:** Voice dictation, Computer Use on Linux, platform-specific sandbox rules, MCP OAuth, Assistant notes in timeline
- **Differentiation:** Tightest GitHub integration; fastest micro-release cadence (4 releases in 24h); Computer Use on Linux is a first-mover feature
- **Weakness:** Discussions are not used; MCP OAuth blocks paste on Windows; credential manager flooding; clipboard reliability regressions; keychain support gaps on Linux

### OpenCode (Anomaly)
- **Target:** Power users seeking a self-hosted, plugin-extensible CLI; developers who want Claude Code compatibility with local model support
- **Technical focus:** Agent Plugins standard, connection pooling for remote MCP, native Rust terminal client, session state durability
- **Differentiation:** Vendor-neutral Agent Plugins standard adoption; open-source with self-hosting options; native Rust client for lean deployments; ACP protocol support in discussions
- **Weakness:** Community size is smallest; payment processing issues (unrelated to code but impacts sustainability); P1 security issues (approval gate bypass) need faster response

### Qwen Code (Alibaba/Qwen)
- **Target:** Developers in the Qwen/DashScope ecosystem; users prioritizing cost efficiency via self-hosted models
- **Technical focus:** SIMD-accelerated session scanning, incremental append indexing, streaming delta normalization, conditional hook execution, CI/CD pipeline optimization
- **Differentiation:** Strongest performance optimization culture (SIMD, incremental indexing, polling caching); comprehensive MCP configuration; remote Docker runner management
- **Weakness:** CI pipeline instability (multiple gate failures with 250+ comment threads); streaming delta text drop bug; MCP approval gate security issue; subscription management gaps

### Pi (Earendil Works)
- **Target:** Researchers and power users wanting a highly extensible, Rust-based CLI with durability primitives and ACP protocol interest
- **Technical focus:** Durable multi-agent sessions, pi-durable framework, external account plugin architecture, Claude Agent provider migration
- **Differentiation:** ACP (Agent Client Protocol) community interest (58 👍); highest issue-closure rate (21/24 today); external account plugin system; pi-durable framework for research
- **Weakness:** No releases in 24h; smaller community; durability bugs in sleep-wake handling; OAuth token lifecycle issues in subprocess model

---

## 5. Community Momentum & Maturity

### By Activity Volume

| Tier | Tools | Indicators |
|------|-------|------------|
| **Tier 1 (High velocity)** | OpenAI Codex, Gemini CLI, Qwen Code | 20+ PRs reviewed/merged per day, active alpha/beta tracks, 50 issues each in tracker |
| **Tier 2 (Steady cadence)** | Claude Code, GitHub Copilot CLI, OpenCode | Regular stable releases, active issue triage, meaningful PR throughput |
| **Tier 3 (Low velocity)** | Pi | Small team, high triage responsiveness, sporadic releases, strong technical depth |

### By Community Health

| Tool | Health Signals | Risk Factors |
|------|---------------|--------------|
| **OpenAI Codex** | Strong discussions (Ideas, Q&A, Show & Tell); active RFC participation; 20+ PRs daily; alpha/beta tracks | MCP process leak unresolved 6+ months; rate-limit false positives degrading trust |
| **Claude Code** | High engagement on enterprise features; security PR merged quickly (#115627) | Critical bugs (iOS regression, PowerPoint data loss) unresolved; P1 issues accumulate |
| **Gemini CLI** | Fastest PR review rate; active contributor community; clear technical roadmap | Generalist agent hangs; subagent context reporting gaps; desktop app stability |
| **GitHub Copilot CLI** | Rapid micro-release cadence; first-mover Computer Use on Linux | MCP OAuth blocks paste; clipboard regressions; Linux keychain gaps; no Discussions channel |
| **OpenCode** | Agent Plugins standard adoption; native Rust client; ACP protocol interest | Security issue (approval gate bypass); payment processing concerns; smallest community |
| **Qwen Code** | Performance culture (SIMD, incremental indexing); comprehensive feature set | CI pipeline instability; streaming bug; MCP security issue; gate failures block all merges |
| **Pi** | Highest triage responsiveness; strong architecture; ACP community interest | No releases in 24h; OAuth subprocess fragility; durability sleep-wake bugs |

### By Release Quality

| Tool | Release Notes Quality | Changelog Completeness |
|------|----------------------|----------------------|
| **Claude Code** | Excellent — release comparison links, detailed feature tables | High |
| **OpenAI Codex** | Excellent — breaking changes, migration notes, bug fixes separated | High |
| **Gemini CLI** | Good — feature descriptions with contributor attribution | Medium |
| **GitHub Copilot CLI** | Good — feature highlights in bullet format | Medium |
| **OpenCode** | Good — semantic versioning, clear feature scope | Medium |
| **Qwen Code** | Adequate — feature lists, no migration guidance | Low-Medium |
| **Pi** | Adequate — basic change descriptions | Low |

---

## 6. Trend Signals

### Industry Trends Observable from Community Feedback

**1. MCP as a First-Class Platform**
MCP is no longer a nice-to-have—it is a required platform capability. Every tool community is grappling with MCP authentication (OAuth, token rotation, host allowlists), MCP security (approval gate bypasses), and MCP scalability (connection pooling, server lifecycle). The Agent Plugins standard (adopted by OpenCode, discussed by Pi) signals a push toward standardized plugin packaging beyond raw MCP.

**2. Enterprise Controls Are Table Stakes**
Admin-managed effort levels (Claude Code), platform-specific sandbox rules (Copilot CLI), organization-wide project contexts (Claude Code), and authenticated MCP registries (Codex, Copilot CLI) indicate that AI CLI tools are transitioning from individual developer tools to enterprise-managed infrastructure. This mirrors the evolution of traditional developer tools (IDEs, CI systems) from personal productivity to organizational standards.

**3. Multi-Agent Session Management Is Unsolved**
Every tool has distinct but related problems: subagent lifecycle isolation, session handover, context compaction under model switches, and hosted session concurrency. No tool has a canonical solution. This is the most active area of community discussion and represents the next frontier for CLI tooling reliability.

**4. Streaming and Provider Compatibility Remain Fragile**
The Qwen Code streaming delta text drop bug and OpenAI Codex's rate-limit false positives both demonstrate that API compatibility layers introduce subtle regressions. As tools support more providers (OpenAI, Anthropic, Google Vertex, OCI, local llama.cpp), the combinatorial surface of provider-specific behaviors grows. This suggests a need for standardized provider compatibility test suites.

**5. Platform-Specific Sandboxing Is a Persistent Challenge**
Windows-specific issues (renderer freezes, sandbox exit codes, Credential Manager flooding, long path handling) appear across four tools simultaneously. Linux/WSL and macOS sandbox behaviors also diverge significantly. This indicates that sandbox portability is harder than anticipated and that each platform requires dedicated validation infrastructure.

**6. Developer Experience Beyond the Core Loop**
Voice dictation (Copilot CLI), Vim mode (Codex), MCP tool discovery in browsers (Claude Code), and Web Shell improvements (Qwen Code) indicate that UX refinements are becoming competitive differentiators. The gap between "functional" and "polished" CLI experience is narrowing, pushing tools to invest in interaction quality alongside core capability.

**7. Cross-Tool Protocol Interest**
Pi's strong community interest in ACP (Agent Client Protocol, 58 👍) and OpenCode's discussions about ACP compatibility suggest that the community is dissatisfied with vendor lock-in. A standard protocol for editor-agent communication could unlock competitive pressure on tooling quality rather than model exclusivity—a significant architectural decision for the ecosystem's future.

**8. Security Is Converging to the Forefront**
Malware comments disguised as bug fixes (Claude Code's new detection workflow), MCP approval gate bypasses (Qwen Code, Copilot CLI), OAuth token rotation losses (Pi, Gemini CLI), and credential manager flooding (Copilot CLI) all indicate that the security surface area is expanding as tools gain more system-level access. This trend will demand formal threat modeling and security audits as tools mature.

---

*Report compiled from GitHub activity data across 7 repositories on 2026-12-09. All issue/PR references link to public repositories.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

<think>The user wants me to analyze the Claude Code Skills community activity data and generate a highlights report. Let me examine the data carefully.

## Analyzing the Data

### Popular Pull Requests (top 20 sorted by comments)
Looking at the PRs, I notice that ALL of them show `Comments: undefined` and `👍: 0`. This means the comment counts aren't actually populated in the data, so I can't really rank by comments. Let me work with what I have:

The PRs mentioned are:
1. #1742 - fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
2. #1298 - fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
3. #1245 - Add notion-spec-to-implementation and quantitative-resume-auditor skills
4. #1980 - webapp-testing: avoid shell=True in with_server.py
5. #1792 - fix(docx): report LibreOffice timeout as an error and verify the output
6. #1771 - feat(skills): add proofcore-contract-auditor for smart contract notarization
7. #1734 - Detect orphaned docx comments
8. #1730 - fix(academy-guide): replace dead academy.claude.com/resources URLs
9. #1703 - Add md2video-audio skill
10. #525 - Add pyxel skill for retro game development
11. #2019 - fix(xlsx): resolve worksheet-scoped defined names and aliases in external_links_at_risk
12. #1975 - pptx: reject --cols below 1 in thumbnail.py
13. #1681 - fix(skill-creator): support direct execution of package_skill.py and update usage paths
14. #514 - Add document-typography skill: typographic quality control for generated documents


15. #2108 - docs: clarify document skills snapshot status and sync relationship
16. #1997 - fix(skill-creator): parse YAML frontmatter scalars correctly
17. #1977 - algorithmic-art: wrapAround() now wraps
18. #1976 - webapp-testing: report textarea and select correctly in element_discovery.py
19. #1615 - Add scnet-hpc skill
20. #538 - fix(pdf): correct case-sensitive file references in SKILL.md

### Community Issues (top 15 sorted by comments)
Issues with comment counts:
1. #492 - Security: Community skills distributed under anthropic/ namespace enable trust boundary abuse - 46 comments, 3 👍
2. #228 - Enable org-wide skill sharing in Claude.ai - 17 comments, 8 👍
3. #556 - run_eval.py: claude -p never triggers skills/commands (0% trigger rate across all queries) - 13 comments, 7 👍
4. #1329 - Proposing a second skill: compact-memory (symbolic notation for compact agent state) - 10 comments, 0 👍
5. #62 - All my skills have disappeared an now i get errors - 10 comments, 2 👍
6. #1385 - [Proposal] Reasoning Quality Gate Pipeline - 8 comments, 1 👍
7. #202 - skill-creator should be updated to best practice - 8 comments, 1 👍
8. #1143 - [Feature Request] Ability to change account email address - 7 comments, 21 👍
9. #1352 - skill-creator: run_eval.py parallel workers cross-match skill UUIDs - 6 comments, 3 👍
10. #412 - Skill proposal: agent-governance — safety patterns for AI agent systems - 6 comments, 0 👍
11. #189 - document-skills and example-skills plugins install identical content - 6 comments, 9 👍
12. #2064 - theme-factory: description says what the skill does but not when to use it - 5 comments, 0 👍
13. #1487 - `claude-api` skill eagerly injects ~156k tokens - 5 comments, 0 👍
14. #1120 - xlsx recalc.py crashes on Windows: unguarded socket.AF_UNIX access - 5 comments, 0 👍
15. #2018 - docx: merge_runs.py drops run-local namespace declarations - 4 comments, 0 👍

The PR data shows all entries with undefined comments and 0 reactions, which makes direct comparison impossible. I should treat this as a ranking based on recency or issue severity rather than engagement metrics.

Looking at the actual content, several PRs stand out as particularly valuable: #1742 addresses MCP SDK compatibility issues, #1980 tackles security concerns, #525 introduces a new game development capability, and #1298 includes evaluation framework improvements. These represent significant functional additions or critical fixes.

For the most-discussed PRs, I'll evaluate based on technical impact and relevance to Claude Code's core functionality. The MCP builder fix, security patches, and new skill integrations like the proofcore-contract-auditor appear most substantial. The skill-creator evaluation framework and document-related fixes also merit attention as they affect how skills are validated and how Claude handles file processing.

The issues reveal clear patterns in what users need most. Trust and security concerns dominate with namespace issues, while collaboration features like org-wide sharing are heavily requested. The evaluation system itself has bugs that prevent skills from triggering properly, which undermines the entire system. Users want better organizational control and clearer skill boundaries.

Several skills show strong potential for adoption: the proofcore-contract-auditor addresses a real gap in smart contract auditing, the notion-spec-to-implementation bridges specification to execution, md2video-audio creates a practical content pipeline, and pyxel brings retro game development capabilities. Document-typography fills a quality control need that affects how Claude Code presents its outputs.

The underlying pattern is clear: people need Claude Code to handle domain-specific workflows and file formats reliably. They're looking for skills that integrate specialized tools—whether that's Notion, smart contract platforms, or video generation—into Claude Code's workflow. The emphasis on security and organizational control suggests this is becoming a production consideration rather than just experimentation.
</think>


# Claude Code Skills Community Highlights Report

*Data as of 2026-12-09 | Source: anthropics/skills*

---

## 1. Top Skills Ranking

The following Skills (PRs) represent the most substantive contributions by technical depth and community relevance. Since PR comment counts are unavailable, ranking reflects **issue linkage, fix scope, and novelty**.

| # | PR | Skill / Fix | Functionality | Status |
|---|-----|-------------|---------------|--------|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) | `mcp-builder` (MCP ≥2.0 support) | Adapts the MCP builder skill to SDK v2's renamed `streamable_http_client` module and new `http_client` configuration API for custom headers. Fixes trust boundary issues in external MCP connections. | **OPEN** |
| 2 | [#1980](https://github.com/anthropics/skills/pull/1980) | `webapp-testing` (shell injection fix) | Eliminates `subprocess.Popen(shell=True)` in `with_server.py` to prevent CWE-78 command injection when user/agent input flows into shell commands. | **OPEN** |
| 3 | [#525](https://github.com/anthropics/skills/pull/525) | `pyxel` (retro game development) | Enables Claude Code to create, debug, and verify retro games built with the [Pyxel](https://kitao.dev/pyxel/) Python engine—headless runs, frame inspection, and state-driven task verification. | **OPEN** |
| 4 | [#1771](https://github.com/anthropics/skills/pull/1771) | `proofcore-contract-auditor` | Provides automated static analysis of Solidity and Rust smart contracts, anchoring cryptographic audit proofs onto the TON Blockchain via ProofCore's zero-storage Merkle protocol. Targets Web3 developers. | **OPEN** |
| 5 | [#1298](https://github.com/anthropics/skills/pull/1298) | `skill-creator` (eval hardening) | Isolates trigger evaluations across workers, fixes `select()` on subprocess pipes (Windows compatibility), prevents unrelated tools from stopping scans, and correctly classifies runtime failures as non-triggers. | **OPEN** |
| 6 | [#514](https://github.com/anthropics/skills/pull/514) | `document-typography` | Enforces typographic quality in AI-generated documents—prevents orphan words (1–6 at line end), widow paragraphs (section headers at page bottom), and numbering misalignment. | **OPEN** |
| 7 | [#1703](https://github.com/anthropics/skills/pull/1703) | `md2video-audio` | Zero-cost pipeline that compiles Markdown documents into MP4 videos with realistic human-like voiceovers via Marp-to-slides conversion. | **OPEN** |

---

## 2. Community Demand Trends

Issues reveal concentrated demand across five vectors:

**A. Security & Trust Architecture**  
The #1 issue by far is [#492](https://github.com/anthropics/skills/issues/492) (46 comments)—the community flagged that community-made skills are distributed under the `anthropic/` namespace, enabling impersonation of official skills and abuse of user-granted elevated permissions. This is a systemic trust-boundary vulnerability.

**B. Organizational Collaboration**  
Issue [#228](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍) requests native org-wide skill sharing without manual export/import workflows. This is blocking enterprise adoption.

**C. Evaluation & Trigger Reliability**  
Issue [#556](https://github.com/anthropics/skills/issues/556) (13 comments, 7 👍) and [#1352](https://github.com/anthropics/skills/issues/1352) (6 comments, 3 👍) both report that `run_eval.py` produces 0% trigger rates—affecting skill optimization, developer confidence, and CI pipelines. Parallel workers cross-match UUIDs, silently corrupting results.

**D. Cross-Platform Robustness**  
Windows-specific failures appear in multiple issues: `xlsx/recalc.py` crashes on `socket.AF_UNIX` ([#1120](https://github.com/anthropics/skills/issues/1120)), the `skill-creator` eval harness fails on Windows subprocess handling ([#1298](https://github.com/anthropics/skills/pull/1298)).

**E. Domain-Specific Workflows**  
Feature proposals cluster around vertical domains: agent governance ([#412](https://github.com/anthropics/skills/issues/412)), compact-memory notation for long-running agents ([#1329](https://github.com/anthropics/skills/issues/1329)), quality-gate pipelines for reasoning verification ([#1385](https://github.com/anthropics/skills/issues/1385)).

---

## 3. High-Potential Pending Skills

These PRs have strong technical merit and could merge soon:

| PR | Skill | Why It Matters |
|----|-------|----------------|
| [#1245](https://github.com/anthropics/skills/pull/1245) | `notion-spec-to-implementation` + `quantitative-resume-auditor` | Two new skills in one PR—translates Notion pages into implementable tasks AND audits resumes quantitatively. High utility for product + HR workflows. |
| [#1615](https://github.com/anthropics/skills/pull/1615) | `scnet-hpc` | SSH/Slurm HPC cluster management via profiles—opens Claude Code to scientific computing environments. Niche but high-value. |
| [#2108](https://github.com/anthropics/skills/pull/2108) | Document skills sync clarification | Meta-change that documents the skill sync relationship, reducing user confusion about which skills are canonical vs. synced. |
| [#1997](https://github.com/anthropics/skills/pull/1997) | `skill-creator` YAML scalar parsing | Fixes metadata divergence between YAML frontmatter and what optimization commands receive—critical for reliable skill evaluation. |

---

## 4. Skills Ecosystem Insight

> **The community's most concentrated demand is for reliable, security-hardened skill evaluation tooling and cross-platform document-processing skills—fixing the evaluation pipeline is a prerequisite for every other Skill improvement.**

---

### Key Takeaway

The Skills ecosystem is maturing rapidly but faces three structural bottlenecks: **evaluation reliability** (silent failures in `run_eval.py`), **security hygiene** (namespace impersonation, shell injection vectors), and **platform parity** (Windows compatibility). The most active community energy is directed at resolving these foundational issues, which will unlock higher-quality contributions across all domain-specific Skill categories.

---

<think>The user wants me to generate a Claude Code community digest for 2026-12-09 based on the provided GitHub data. Let me analyze the data and structure it according to the requested format.

Key data points:
1. **Latest Release**: v2.1.340 - Added lockedEffortLevel for admins and Google sign-in for organizations using Vertex AI

2. **Latest Issues** (50 total, top 30 by comment count):
   - #108975: iOS App messages not reaching Claude mid-turn (19 comments, 12 👍)
   - #65858: VSCode native extension in-session text search (16 comments, 18 👍)
   - #111743: Max plan unexpired limit resets issue (15 comments, 2 👍)
   - #98256: MCP elicitation auto-declined in VSCode (13 comments, 31 👍)
   - #76809: WebMCP tool discovery in Chrome (8 comments, 26 👍)
   - #98097: OAuth 403 insufficient_scope re-auth bug (6 comments, 0 👍)
   - #98220: skillOverrides disabling plugin skills (5 comments, 15 👍)
   - #100284: Desktop Remote Control folder limit (4 comments, 19 👍)
   - #91716: /auto-mode-setup scope bug (4 comments, 3 👍)
   - #113964: VSCode --scope unknown option on Windows (4 comments, 0 👍) - CLOSED
   - #90606: Remote Control permission dialogs only on host (4 comments, 1 👍)
   - #114161: Adaptive thinking never triggers (4 comments, 0 👍)
   - #102566: Detect diverging threads feature (3 comments, 0 👍) - CLOSED
   - #115625: Cloud stop check commits with user key (3 comments, 0 👍)
   - #115622: Browser action rules blocking test payments (3 comments, 0 👍)
   - #108942: /compact hides chat history (3 comments, 0 👍)
   - #104247: /permissions lists rules twice (3 comments, 0 👍) - CLOSED
   - #114078: VSCode config-cache OAuth token refresh bug (2 comments, 1 👍)
   - #103923: RTL text alignment in VSCode (2 comments, 11 👍)
   - #115676: 5-hour usage limit displayed as monthly (2 comments, 0 👍)
   - #111704: Desktop right pane close behavior (2 comments, 1 👍) - CLOSED
   - #112734: Effort shows "High" but reasoning effort 15 (2 comments, 2 👍)
   - #114412: Parent and child projects shared context (1 comment, 1 👍)
   - #115231: Re-inject guardrail file on every turn (1 comment, 0 👍)
   - #115230: Browser access to editor in cloud sessions (1 comment, 0 👍)
   - #114396: PowerPoint COM automation data loss (1 comment, 0 👍)
   - #112214: [CLOSED]
   - #111706: Opus 5.5 reasoning regression (1 comment, 1 👍)
   - #115696: Shared repo-level context across Projects (0 comments, 0 👍)
   - #115695: Can't create organization-wide project (0 comments, 0 👍)

3. **Latest Pull Requests** (2 items):
   - #115627: Add workflow to hide malware comments (security fix)
   - #95698: Run ralph-wiggum and output-style hooks through bash (plugin fix)

Now I'll organize this into the requested digest format.
</think>


# Claude Code Community Digest

**Date:** December 9, 2026
**Source:** github.com/anthropics/claude-code

---

## 1. Today's Highlights

Claude Code v2.1.340 ships two significant enterprise-focused additions: **locked effort levels** for organization-wide admin control and **Google sign-in integration** for Vertex AI-managed organizations. Meanwhile, the community addresses a critical security concern with a new workflow to detect and hide malware comments disguised as bug fixes—a reminder that even open source collaboration requires vigilance against social engineering attacks.

---

## 2. Releases

### v2.1.340
Two enterprise admin features landed in this release:

| Feature | Description |
|---------|-------------|
| `lockedEffortLevel` | Admins can now lock the effort level setting for their entire organization, preventing users from overriding organizational policy preferences. |
| Google Sign-in | Organizations using Vertex AI and managed via Anthropic's Enterprise Admin Console can now use Google authentication instead of gcloud credentials. |

[Release Notes](https://github.com/anthropics/claude-code/releases/tag/v2.1.340) · [Compare Versions](https://github.com/anthropics/claude-code/compare/v2.1.339...v2.1.340)

---

## 3. Hot Issues

### 🔴 Critical Bugs

**1. [BUG] Messages Sent from iOS App Mid-Turn No Longer Reach Claude Until the Turn Ends** (#108975)
- **Author:** yaanfpv | **Comments:** 19 | **👍:** 12
- **Platforms:** macOS, iOS | **Regression**
- Messages sent from the Claude iOS app during an active turn fail to deliver until the turn completes, causing significant workflow disruption for mobile users.
- [View Issue](https://github.com/anthropics/claude-code/issues/108975)

**2. [BUG] MCP elicitation: capability is declared but requests are auto-declined in interactive VSCode sessions** (#98256)
- **Author:** chris-cummings | **Comments:** 13 | **👍:** 31
- **Platforms:** macOS, VSCode | **Areas:** MCP, IDE | **Has reproduction**
- MCP servers declare elicitation capabilities but requests are automatically declined in VSCode "print mode," breaking the expected interactive workflow for 31 users who 👍'd this.
- [View Issue](https://github.com/anthropics/claude-code/issues/98256)

**3. [BUG] VS Code extension /mcp dialog fails with `error: unknown option '--scope'` on Windows** (#113964) ✅ *RESOLVED*
- **Author:** Nisala-Dev-Axis | **Comments:** 4 | **Platform:** Windows
- Quick turnaround on this Windows-specific MCP server addition failure—issue now closed, suggesting a fix was merged.
- [View Issue](https://github.com/anthropics/claude-code/issues/113964)

**4. [BUG] Adaptive thinking never triggers for entire session (0 thinking blocks in 108 requests)** (#114161)
- **Author:** ckr-git | **Comments:** 4 | **Platform:** Windows | **Model:** Opus 5.5
- On xhigh effort with Opus 5.5, the model produced zero thinking blocks across 108 API requests—directly impacting reasoning quality for affected users.
- [View Issue](https://github.com/anthropics/claude-code/issues/114161)

**5. [BUG] Desktop Code tab: editing a message after /compact hides all earlier chat history** (#108942)
- **Author:** DavidTeju | **Comments:** 3 | **Platform:** macOS | **Area:** Desktop
- After session compaction, rewinding any message causes the entire prior conversation to disappear—a serious UX bug for long sessions.
- [View Issue](https://github.com/anthropics/claude-code/issues/108942)

### 🟡 Notable Issues

**6. [BUG] Remote Control: permission dialogs render only on host terminal, hanging session** (#90606)
- **Author:** thinhhn | **Comments:** 4 | **👍:** 1 | **Platform:** WSL
- Sessions driven remotely cannot respond to permission prompts since they only appear on the host—effectively locking out remote users.
- [View Issue](https://github.com/anthropics/claude-code/issues/90606)

**7. [BUG] Cloud stop check tells agents to commit as Claude when repo signs with user's own key** (#115625)
- **Author:** ericdew | **Comments:** 3 | **Platform:** Web | **Area:** claude-code-web
- Cloud commit detection fails to recognize user SSH keys, forcing incorrect attribution in signed repositories.
- [View Issue](https://github.com/anthropics/claude-code/issues/115625)

**8. [BUG] VS Code extension: RTL messages get wrong alignment** (#103923)
- **Author:** mdsanaei | **Comments:** 2 | **👍:** 11 | **Platform:** VSCode | **Area:** Accessibility
- Persian, Arabic, and Hebrew text renders with right-aligned text but left-side markers—accessibility concern affecting 11 users.
- [View Issue](https://github.com/anthropics/claude-code/issues/103923)

**9. [BUG] PowerPoint COM automation + Quit() closes user's open presentations without saving** (#114396)
- **Author:** pbh0330 | **Comments:** 1 | **Platform:** Windows | **Data Loss**
- Third report of this critical data loss bug—the automation prematurely closes unsaved presentations. Previously reported in #90163 and #106370 (both auto-closed as stale).
- [View Issue](https://github.com/anthropics/claude-code/issues/114396)

**10. [BUG] Desktop Code tab: effort shows "High" but model receives reasoning effort 15** (#112734)
- **Author:** matthewbuxtonLKWD | **Comments:** 2 | **👍:** 2 | **Platform:** macOS
- UI displays "High" effort but the model actually receives reasoning effort of 15, causing unexpected behavior for users relying on effort settings.
- [View Issue](https://github.com/anthropics/claude-code/issues/112734)

---

## 4. Key PR Progress

### Active Pull Requests

**1. [SECURITY] Add a workflow that hides malware comments** (#115627)
- **Author:** poteat | **Created:** 2026-12-09
- **Summary:** Addresses a social engineering attack vector where new accounts respond to bug reports with PowerShell commands that download and execute hidden scripts. The workflow automatically hides comments containing suspicious PowerShell download-execute patterns from non-contributors.
- **Impact:** Critical security enhancement protecting community members from malicious "fix" scripts.
- [View PR](https://github.com/anthropics/claude-code/pull/115627)

**2. fix(plugins): run ralph-wiggum and output-style .sh hooks through bash with a quoted path** (#95698)
- **Author:** claude[bot] | **Created:** 2026-09-20 | **Updated:** 2026-12-08
- **Summary:** Fixes three bundled plugins (`ralph-wiggum`, `output-style`) where hook scripts were registered as bare unquoted paths, causing failures with spaces in file paths. Now runs hooks through bash with proper quoting.
- **Plugins affected:** `ralph-wiggum` (Stop hook), `output-style` (output-style hook)
- [View PR](https://github.com/anthropics/claude-code/pull/95698)

---

## 5. Feature Request Trends

### Most-Requested Features (by 👍 count)

| Feature | Issue | 👍 | Category |
|---------|-------|-----|----------|
| In-session text search (Ctrl+F) within VSCode conversation | [#65858](https://github.com/anthropics/claude-code/issues/65858) | 18 | IDE Enhancement |
| Desktop Remote Control: increase folder limit beyond 6 | [#100284](https://github.com/anthropics/claude-code/issues/100284) | 19 | Desktop |
| WebMCP tool discovery in Claude in Chrome | [#76809](https://github.com/anthropics/claude-code/issues/76809) | 26 | Browser Extension |
| `skillOverrides` to disable individual plugin skills | [#98220](https://github.com/anthropics/claude-code/issues/98220) | 15 | Plugins |
| RTL text alignment fixes for VSCode extension | [#103923](https://github.com/anthropics/claude-code/issues/103923) | 11 | Accessibility |

### Emerging Feature Themes

**1. Multi-Project Context Management**
- Requests for shared repo-level context across multiple Projects (#115696), parent/child project relationships (#114412), and thread divergence detection with forking (#102566 - now closed) all point to growing demand for better context organization in long-running sessions.

**2. Enhanced Remote/Hybrid Workflows**
- Desktop Remote Control improvements (folder limits, permission dialog rendering), cloud session browser access (#115230), and guardrail re-injection on every turn (#115231) indicate users want more control over autonomous agent behavior.

**3. MCP Ecosystem Expansion**
- WebMCP discovery, better OAuth scope handling (#98097), and elicitation improvements (#98256) show the MCP ecosystem is maturing but still has rough edges.

---

## 6. Developer Pain Points

### High-Frequency Frustrations

| Pain Point | Affected Users | Frequency |
|------------|----------------|-----------|
| **MCP elicitation failures in VSCode** | VSCode extension users | 31 👍, ongoing |
| **iOS/mobile message delivery issues** | Mobile users | 19 👍, regression |
| **Adaptive thinking / reasoning effort inconsistencies** | Opus 5.5 users | Multiple reports |
| **Permission dialogs in Remote Control** | Remote session users | Blocks workflow entirely |
| **Windows-specific MCP failures** | Windows users | Recurring platform issues |
| **Session compaction destroys history** | Long-session users | Critical UX bug |
| **Data loss in Office automation** | Windows PowerPoint users | 3+ reports, unfixed |

### Platform Distribution of Issues

```
macOS:       ████████████ 14 issues
Windows:     █████████ 9 issues
Web/Cloud:   ████ 4 issues
VSCode:      ██████████████ 14 issues (overlapping)
```

### Most Active Issue Areas

| Area | Issue Count | Trend |
|------|-------------|-------|
| Desktop | 8 | ↗️ Increasing |
| MCP | 6 | → Stable |
| VSCode | 7 | → Stable |
| Permissions | 4 | → Stable |
| Auth/OAuth | 3 | ↗️ Growing |
| Model/Reasoning | 4 | ↗️ Increasing |

---

## Summary

The December 9th digest reveals a product maturing in enterprise features (v2.1.340's admin controls) while still wrestling with core UX issues across platforms. The malware comment workflow (#115627) demonstrates the community's proactive security posture. Priority attention should go to the iOS message delivery regression (#108975), MCP elicitation failures (#98256), and the persistent PowerPoint data loss bug (#114396)—all with significant user impact and ongoing community engagement.

---

*Digest generated from GitHub data · Issues: 50 total, 30 analyzed · PRs: 2 analyzed · Last data sync: 2026-12-09*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

<think>Let me analyze the GitHub data provided and generate a structured digest for the OpenAI Codex community for 2026-12-09.

Let me go through the data:

**Latest Releases (last 24h):**
- rust-v0.175.0 - Major features: `codex exec --cloud`, `/diff` improvements, tui.max_conversation settings
- Multiple alpha releases: v0.176.0-alpha.40-45, v0.177.0-alpha.1, v0.175.0-alpha.28.1

**Latest Issues (50 total, top 30 shown):**
Most commented issues:
1. #30408 - MCP server processes leak (9+ GB RSS) - 78 comments, 23 👍
2. #30043 - macOS GUI apps SIGABRT - 31 comments, 16 👍
3. #65302 - Cloud workspace state issues - 15 comments
4. #45061 - Gambling/adult text in titles - 13 comments
5. #65794 - Rate limits "at capacity" - 11 comments, 4 👍
6. #47289 - Windows touch input issues - 11 comments
7. #66299 - codex not working rate limits - 9 comments
8. #65894 - "at capacity" rate limits - 9 comments, 1 👍
9. #26763 - Usage limit after plan downgrade - 9 comments, 6 👍
10. #65771 - Pro account unusable - 7 comments, 2 👍
11. #66017 - Codex unusable - 6 comments, 3 👍
12. #55746 - All models at capacity - 6 comments


13. #22029 - Local Secret Store request - 4 comments, 2 👍
14. #66322 - Capacity issues - 4 comments
15. #49340 - SSH config ownership WSL2 - 4 comments, 2 👍
16. #56512 - Windows session resources - 4 comments
17. #49508 - Android browser app request - 4 comments
18. #51317 - Chat titles AI renaming - 3 comments
19. #35398 - Windows slash-command scrollbar - 3 comments
20. #65048 - Remote cache alternates - 3 comments

The community is experiencing several critical pain points: memory leaks in MCP servers consuming significant resources, persistent rate limiting despite available quotas, and platform-specific issues across macOS, Windows, and WSL environments. Storage and state management problems also appear frequently, along with feature requests for enhanced security (secret storage) and cross-platform support (Android browser integration).

Multiple workflow improvements have been merged recently—plugin mentions, thread views, Vim mode support, and TUI stability enhancements. These address UI/UX gaps and testing reliability. The focus has shifted toward improving local development workflows and session management capabilities.

Recent work also includes MCP optimization by skipping unnecessary server lookups, cross-platform clipboard handling for OpenBSD, and analytics test stability improvements. Visual regression coverage has been expanded, and there's movement toward per-model tool restrictions with host configuration options.

Community discussions are exploring how to maintain context across extended conversations, with feature requests for session handover and unified project management. Debugging tools for MCP servers and experimental approaches like H0 language integration are emerging as areas of interest.
</think>


# OpenAI Codex Community Digest

## December 9, 2026

---

## Today's Highlights

Codex v0.175.0 shipped a major `codex exec --cloud` feature enabling script-driven cloud task execution with streaming JSON output, while alpha builds for v0.176 and v0.177 continue rapid iteration. The community is grappling with two critical issues: a memory leak in MCP server processes accumulating 9+ GB RSS unresolved since June, and a widespread "Selected model is at capacity" degradation affecting users across Plus and Pro tiers. On the positive side, the TUI received significant polish today with Vim mode numeric prefixes, live thread view persistence, and plugin mention preservation.

---

## Releases

### Stable: `codex-cli` v0.175.0

| Feature | Description |
|---|---|
| **`codex exec --cloud`** | Run Cloud tasks from scripts, resume existing Cloud threads, and stream results as JSON (`--json-stream`). Resolves #65586. |
| **Enhanced `/diff`** | Now shows staged, unstaged, and untracked changes across the entire worktree, even when invoked from a subdirectory. (#65094, #65211) |
| **`tui.max_conversation`** | New configuration to limit conversation history retained in the TUI. |

**Source:** [github.com/openai/codex/releases/tag/rust-v0.175.0](https://github.com/openai/codex/releases/tag/rust-v0.175.0)

### Alpha Track

| Tag | Notes |
|---|---|
| `rust-v0.177.0-alpha.1` | First alpha for the next milestone. |
| `rust-v0.176.0-alpha.40–45` | Rolling alpha releases; likely stabilizing toward beta. |
| `rust-v0.175.0-alpha.28.1` | Patch on the stable branch. |

**Source:** [github.com/openai/codex/releases](https://github.com/openai/codex/releases)

---

## Hot Issues

### 1. [MCP Server Process Leak — 9+ GB RSS](https://github.com/openai/codex/issues/30408) — 78 💬 · 23 👍

**Priority: Critical**
The Codex app-server spawns a full set of global MCP server processes for every new thread or conversation and **never terminates them when threads are archived or closed**. Over time, orphaned processes accumulate unboundedly. Reports confirm 9+ GB RSS consumption on macOS. The issue has been open since June 28, 2026, and continues to receive daily confirmations. This is the single most-commented open issue in the repository.

---

### 2. [macOS GUI Apps Crash with SIGABRT in Sandbox](https://github.com/openai/codex/issues/30043) — 31 💬 · 16 👍

**Priority: High**
Launching GUI applications (Chrome, LibreOffice) from a Codex sandboxed shell crashes the target app immediately with `SIGABRT` at `_RegisterApplication`. Reproducible on macOS across multiple applications, suggesting a fundamental sandbox privilege or Mach port registration issue rather than an app-specific bug.

---

### 3. [Gambling/Adult Text Injected into Auto-Generated Titles](https://github.com/openai/codex/issues/45061) — 13 💬

**Priority: Medium**
Codex auto-generates conversation titles containing unrelated gambling/adult/spam Chinese text (e.g., `完成立场测试 国产成人精`, `科研记忆原则 天空彩票网`). This has been observed in both auto-generated conversation titles and agent output, raising concerns about content filtering and model behavior in non-Chinese contexts.

---

### 4. ["Selected model is at capacity" — Persistent 300–360s Retry Loops](https://github.com/openai/codex/issues/65794) — 11 💬 · 4 👍

**Priority: High**
Users on Plus and Pro tiers report persistent "Selected model is at capacity" errors with server-directed 300–360 second retry waits, despite having 99% remaining quota. This issue affects multiple users across platforms (macOS, Windows, Linux) and subscription tiers. A separate report (#65771) confirms the same pattern for Pro accounts for over a week, with only ~20% of requests succeeding.

---

### 5. [Usage Limit Dropped to 0% After Pro → Plus Downgrade](https://github.com/openai/codex/issues/26763) — 9 💬 · 6 👍

**Priority: Medium**
Weekly usage limits appear to reset incorrectly immediately after a subscription downgrade from Pro to Plus. Users report being unable to use Codex despite the downgrade, suggesting a billing/metering synchronization bug at the account tier transition boundary.

---

### 6. [Cloud Workspace State Stale — Newer Checkpoints Not Reflected](https://github.com/openai/codex/issues/65302) — 15 💬

**Priority: Medium**
Long-running ChatGPT Dot workflows experience sustained drops in verified output. Scheduled resumptions repeatedly load an older Linux cloud-workspace state even when newer checkpoints have been written and independently confirmed. This affects reliability of resumable long-running tasks in Codex Cloud.

---

### 7. [v0.175.0 Regression: Quoted Path with Dot Rejected](https://github.com/openai/codex/issues/66554) — 3 💬

**Priority: Medium**
A regression introduced in v0.175.0 causes `-c projects."<path>".…` configuration overrides to be rejected when the quoted path contains a dot (e.g., `/tmp/x/.hidden/ws`). This worked correctly in v0.174.0 and breaks existing workflows relying on dotted path configurations.

---

### 8. [Linux Sandbox: SSH Config Ownership Check Fails on Ubuntu 26.04 / WSL2](https://github.com/openai/codex/issues/49340) — 4 💬 · 2 👍

**Priority: Medium**
On Ubuntu 26.04 LTS under WSL2, Codex CLI 0.159.0+ breaks ordinary SSH/Git commands inside the sandbox because root-owned SSH configuration files appear owned by UID/GID 65534 (nobody). This prevents users from using SSH keys or Git with remote remotes within the sandbox environment.

---

### 9. [ChatGPT Mac App Fails to Start — SQLite Read-Only Database](https://github.com/openai/codex/issues/64926) — 3 💬

**Priority: Medium**
The ChatGPT desktop app on macOS fails to launch entirely with `ERR_SQLITE_ERROR: attempt to write a readonly database` on Apple M5 hardware. This blocks users from accessing Codex on affected machines.

---

### 10. [Fresh Codex Cloud Tasks Start at Stale Repository HEAD](https://github.com/openai/codex/issues/61655) — 3 💬 · 2 👍

**Priority: Medium**
New Codex Cloud tasks using an existing published Cloud environment repeatedly start from an outdated Git commit, even after the repository's default `main` branch has advanced and the new commit is visible through the GitHub API. This undermines reproducibility of Cloud-based workflows.

---

## Key PR Progress

| PR | Change | Impact |
|---|---|---|
| [#66567](https://github.com/openai/codex/pull/66567) | Enable mentions for installed plugins in Codex Cloud | Cloud users can now discover and mention account-installed plugins via autocomplete in the terminal composer. |
| [#66565](https://github.com/openai/codex/pull/66565) | Keep live TUI thread views for side chats | Switching focus between panes no longer loses draft state or transcript entries still arriving from the server. |
| [#66562](https://github.com/openai/codex/pull/66562) | Support numeric counts in TUI Vim mode | Vim motions (`3w`, `2dd`, `2d3w`) now work in the terminal, matching standard Vim behavior. |
| [#66559](https://github.com/openai/codex/pull/66559) | Preserve plugin mentions across TUI submission and recall | Plugin links retain their identity and target parameters when a prompt is recalled for editing. |
| [#66558](https://github.com/openai/codex/pull/66558) | Add account plugin catalog for Cloud picker | Cloud picker now surfaces the signed-in account's installed plugins and uploaded skills independently of local installation. |
| [#66555](https://github.com/openai/codex/pull/66555) | Keep live TUI thread views when switching conversations | Thread views remain attached while another conversation is focused, preserving cursor position and local transcript entries. |
| [#66553](https://github.com/openai/codex/pull/66553) | Stabilize CLI and TUI startup tests | Fixed race conditions in startup screen tests and first-run SQLite migration timing issues in the test suite. |
| [#66550](https://github.com/openai/codex/pull/66550) | Skip MCP server lookup for skills without MCP dependencies | Skills without MCP dependencies no longer trigger unnecessary MCP server lookups, reducing latency. |
| [#66545](https://github.com/openai/codex/pull/66545) | Keep native clipboard contents available on OpenBSD | OpenBSD X11 paste operations no longer retrieve empty clipboard after the copy call returns. |
| [#66530](https://github.com/openai/codex/pull/66530) | Allow hosts to restrict tools per model step | Hosts can now dynamically narrow tool access mid-session via an optional `HostToolPolicy` callback, intersected with the startup policy. |
| [#66528](https://github.com/openai/codex/pull/66528) | Expand UI Tree visual regression coverage | Added 52 visual regression tests to catch theme-dependent and stateful rendering regressions in CI. |
| [#66536](https://github.com/openai/codex/pull/66536) | Show automation review cards in Dot conversations | Dot conversations now display automation review widget titles, providing visible task references for replies. |

---

## Hot Discussions

### 💡 Ideas

[**Keeping long-running Codex conversations on track while exploring related topics**](https://github.com/openai/codex/discussions/64264) — 5 💬
Users struggle to maintain conversation direction across many turns during extended software development, research, and debugging sessions. The author proposes structured context management mechanisms to prevent drift without requiring manual summarization. This aligns with a broader community desire for smarter conversation state management.

[**\[Feature Request\] `/handover` command**](https://github.com/openai/codex/discussions/64787) — 2 💬
Proposes a dedicated command to transfer conversation context into a new chat session while preserving critical context, addressing the fear of losing important context when starting fresh. Compaction alone is insufficient since it cannot know which parts of context are truly essential.

### ❓ Q&A

[**How have I managed to add Codex and ChatGPT chats to the same project?**](https://github.com/openai/codex/discussions/66214) — 1 💬
A user shares a workflow for combining Codex task execution and ChatGPT conversational context within a unified project structure, demonstrating tighter integration patterns between the two modes.

[**Does Codex support separate one-time build and launch approvals with `approval_policy=never`?**](https://github.com/openai/codex/discussions/66463) — 1 💬
Asks whether Codex supports a workflow where `approval_policy = "never"` is set but individual build and launch actions can be authorized separately with one-time approvals and isolated workspaces. A maintainer clarification is pending.

[**How are you debugging/inspecting your MCP Servers?**](https://github.com/openai/codex/discussions/3402) — 2 💬
Community discussion on tooling and techniques for debugging MCP server integrations with Codex, ranging from logging strategies to dedicated inspection proxies.

### 🚀 Show and Tell

[**H0 Tape: a native language for agent readers**](https://github.com/openai/codex/discussions/66094) — 1 👍
An experimental open-source programming language (H0 — Human Zero) designed specifically for coding agents, with compact positional-register instructions. The author shares the language design and released tooling for agent consumption.

[**A Codex-assisted research loop for Ramsey search with resumable proofs**](https://github.com/openai/codex/discussions/66515) — 1 👍
Masao Gate Labs demonstrates using Codex to plan, run, and review computational experiments for Ramsey number research, showing a workflow that handles unfinished cases and independently verifies results.

[**Kith: file claims shared between Codex and Claude Code or Cursor sessions**](https://github.com/openai/codex/discussions/66401) — 1 👍
An MCP server and CLI that records which AI agent owns which files in a repository, enabling safe multi-agent workflows where Codex, Claude Code, or Cursor can coexist without conflicting edits.

[**codex-rust v2.1.0: 6.7 MiB Pure Rust GPU Desktop Client**](https://github.com/openai/codex/discussions/66400) — 1 👍
A community member shares a lightweight (~54 MiB RAM vs the Electron shell's ~1.4 GiB) native Rust desktop client for Codex's app-server JSON-RPC v2 protocol on Windows.

[**C‑Thru: let Codex check a browser tab without taking over your screen**](https://github.com/openai/codex/discussions/66350) — 1 👍
A tool that allows Codex to read browser tabs in the background while the user continues working, with configurable read-only mode and tab access controls.

---

## Feature Request Trends

Analysis of open issues and discussions reveals several dominant feature directions:

| Theme | Evidence | Community Interest |
|---|---|---|
| **Local secret / credential management** | Issue #22029 requests a built-in secret store for API keys, SSH credentials, DB passwords, and deployment tokens | Consistent demand; security-sensitive users want first-class support |
| **Multi-instance process targeting** | Issues #43859, #41040 request PID/window selection for apps sharing a bundle identifier (e.g., multiple Godot editors) | Niche but highly valued by power users with complex multi-window workflows |
| **Smarter conversation management** | Discussions #64264, #64787, and issue #51317 (AI renaming of chat titles) | Strong consensus that context management across long sessions is a pain point |
| **Cross-platform TTY and sandbox parity** | Issues #30043, #49340, #52378, #66545 (OpenBSD clipboard) | Ongoing need for consistent behavior across macOS, Windows, Linux, and BSD variants |
| **Android desktop experience** | Issue #49508 requests a dedicated Android web browser with integrated Codex | Tablet and mobile developers want parity with the desktop app |
| **Windows resource release** | Issue #56512 notes that inactive session resources cannot be safely released on Windows | Memory and resource management on Windows remains a gap |

---

## Developer Pain Points

The most recurring frustrations in the last 24 hours of activity cluster around:

1. **Rate limiting false positives.** The "Selected model is at capacity" error is the most-reported issue category today, affecting users with ample quota remaining. The 300–360 second server-directed retry loops make Codex effectively unusable for affected accounts. This has been ongoing for multiple days across Pro and Plus tiers.

2. **MCP resource leaks.** The MCP server process leak (#30408) is the highest-impact unresolved bug in the repository. Developers running Codex for extended periods report multi-gigabyte memory growth, with no workaround available.

3. **Cloud state reproducibility.** Inconsistent Git HEAD resolution in Cloud workspaces (#61655, #65302) undermines trust in Codex Cloud for automated CI/CD-style workflows.

4. **Subscription and billing synchronization.** Plan downgrade scenarios (#26763) and quota display mismatches create confusion and service interruptions that feel like account lockouts.

5. **Regression in path quoting.** The v0.175.0 regression on dotted paths (#66554) breaks existing configuration setups that worked in v0.174.0, affecting users with complex project structures.

6. **Sandbox compatibility gaps.** SSH config ownership checks failing on modern Linux/WSL2, OpenBSD clipboard issues, and macOS GUI app sandboxing indicate that the sandbox layer has platform-specific rough edges that complicate real-world development workflows.

---

*Digest generated from github.com/openai/codex activity on 2026-12-09. Data covers releases, issues, pull requests, and discussions updated within the last 24 hours.*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

<think>Let me analyze this GitHub data for the Gemini CLI repository and create a structured community digest for 2026-12-09.

Looking at the data:

1. **Latest Releases**: Three releases in the last 24h:
   - v0.73.0-nightly.20261209.g47337ee16 - Docker sandbox image changes
   - v0.74.0-preview.0 - Web search time limit fix, Node 22 multi-stage build
   - v0.73.0 - Stable release with changelog update

2. **Latest Issues**: 50 total, showing top 30 by comment count
   - P1 issues around subagent recovery, generalist agent hangs, browser subagent fails in wayland
   - P2 issues about zero-dependency OS sandboxing, AST-aware file operations, skills/sub-agents usage, browser agent settings, symlinks, tmp scripts, destructive behavior
   - Various other enhancement requests and bug reports

3. **Latest Pull Requests**: 40 total, showing top 20
   - Several fixes around abort signals, session deletion, telemetry
   - Tool call timeout feature
   - Auth signout fixes
   - Background log tail fixes
   - MCP security and pagination improvements

Let me structure this into the requested format.
</think>


# Gemini CLI Community Digest

**Date:** 2026-12-09
**Repository:** [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

---

## 1. Today's Highlights

The Gemini CLI team released **v0.74.0-preview.0** with critical reliability fixes including a time limit for web search operations and abort handling. Community contributors are actively addressing long-standing agent reliability issues—three new PRs from SynthReaper tackle background tool execution, session error propagation, and telemetry privacy controls. The issue tracker shows continued focus on subagent behavior, with P1 bugs around agent hangs and recovery semantics generating the most community discussion.

---

## 2. Releases

### v0.74.0-preview.0
**Notable changes:**
- **Web search reliability**: Added time limit to web search with automatic retry abort on timeout ([#30415](https://github.com/google-gemini/gemini-cli/pull/30415) by @sanvisasanapuri)
- **Docker image optimization**: Shipped bundled CLI on clean multi-stage Node 22 runtime for smaller image footprint ([#30672](https://github.com/google-gemini/gemini-cli/pull/30672) by @DavidAPierce)

### v0.73.0-nightly.20261209.g47337ee16
- **Docker sandbox hardening**: Omitted global npm/npx from default sandbox image with documented opt-in path

### v0.73.0
- Stable release incorporating recent nightly changes and version bumps

---

## 3. Hot Issues

### P1 Priority Issues (Critical)

**1. [Subagent recovery reports GOAL success despite MAX_TURNS interruption](https://github.com/google-gemini/gemini-cli/issues/22323)**
- **Why it matters:** Breaks reliability expectations—subagents appear successful when they hit turn limits without completing analysis
- **Reactions:** 14 comments, 2 👍 | Status: need-retesting, bot-triaged

**2. [Generalist agent hangs indefinitely](https://github.com/google-gemini/gemini-cli/issues/21409)**
- **Why it matters:** Complete workflow blockage for common tasks like folder creation; workaround requires disabling subagents
- **Reactions:** 8 comments, 8 👍 | Status: need-retesting, bot-triaged

**3. [Browser subagent fails in Wayland](https://github.com/google-gemini/gemini-cli/issues/21983)**
- **Why it matters:** Blocks Linux desktop users on modern display servers
- **Reactions:** 4 comments, 1 👍

**4. [Bugreport lacks subagent context](https://github.com/google-gemini/gemini-cli/issues/21763)**
- **Why it matters:** Hinders debugging when subagents encounter errors
- **Reactions:** 2 comments

### P2 Priority Issues (High)

**5. [Zero-Dependency OS Sandboxing via Model's Bash Affinity](https://github.com/google-gemini/gemini-cli/issues/19873)**
- **Why it matters:** Proposes leveraging Gemini 3's native POSIX tool training for security without extra dependencies
- **Reactions:** 9 comments, 1 👍 | Effort: large

**6. [AST-Aware File Operations Investigation](https://github.com/google-gemini/gemini-cli/issues/22745)**
- **Why it matters:** Could reduce token costs and improve precision of code navigation
- **Reactions:** 7 comments | Epic tracking multi-tool improvements

**7. [Gemini ignores custom skills and sub-agents](https://github.com/google-gemini/gemini-cli/issues/21968)**
- **Why it matters:** Custom tooling investment wasted if agent doesn't leverage it
- **Reactions:** 7 comments

**8. [Browser Agent ignores settings.json overrides](https://github.com/google-gemini/gemini-cli/issues/22267)**
- **Why it matters:** Configuration system inconsistency breaks user expectations
- **Reactions:** 5 comments

**9. [Agent creates tmp scripts in random directories](https://github.com/google-gemini/gemini-cli/issues/23571)**
- **Why it matters:** Creates cleanup overhead and pollutes workspaces
- **Reactions:** 4 comments

**10. [Agent should discourage destructive behavior](https://github.com/google-gemini/gemini-cli/issues/22672)**
- **Why it matters:** Safety concern when model reaches for `git reset --force`
- **Reactions:** 4 comments, 1 👍

---

## 4. Key PR Progress

### Recently Opened (Active Development)

| PR | Description | Area |
|----|-------------|------|
| [#30700](https://github.com/google-gemini/gemini-cli/pull/30700) | **Honor abortSignal in read_background_output** — Fixes ReadBackgroundOutputInvocation ignoring AbortSignal during delays and file I/O | tools |
| [#30699](https://github.com/google-gemini/gemini-cli/pull/30699) | **Propagate non-ENOENT session deletion errors** — Prevents swallowing deletion failures silently | core |
| [#30698](https://github.com/google-gemini/gemini-cli/pull/30698) | **Gate gen_ai.system_instructions on logPrompts** — Privacy improvement for telemetry | telemetry |
| [#30590](https://github.com/google-gemini/gemini-cli/pull/30590) | **Add configurable per-tool-call timeout** — New `tools.callTimeout` setting (default 0=disabled) to bound execution time | core, cli |
| [#30587](https://github.com/google-gemini/gemini-cli/pull/30587) | **Preserve oversized single-line background log tails** — Fixes silent empty returns for logs >64KB | tools |
| [#30585](https://github.com/google-gemini/gemini-cli/pull/30585) | **Clear saved Gemini API key on /auth signout** — Fixes credential leakage on re-authentication | cli |
| [#30572](https://github.com/google-gemini/gemini-cli/pull/30572) | **Bound MCP resource pagination and propagate abort signal** — Prevents infinite loops in resource discovery | core |

### Recently Closed (Merged/Resolved)

| PR | Description | Area |
|----|-------------|------|
| [#30459](https://github.com/google-gemini/gemini-cli/pull/30459) | **Regression tests for simple-git unsafe config flags** | extensions |
| [#30456](https://github.com/google-gemini/gemini-cli/pull/30456) | **Restrict SA impersonation token recipients via host allowlist** — Security fix for MCP auth | mcp |
| [#30458](https://github.com/google-gemini/gemini-cli/pull/30458) | **Check root manifest when troubleshooting gallery indexing** — Documentation improvement | extensions |
| [#30443](https://github.com/google-gemini/gemini-cli/pull/30443) | **Add per-request timeout to MCP OAuth discovery fetches** — Prevents indefinite hangs | core |

---

## 5. Feature Request Trends

Analysis of 50 tracked issues reveals these dominant themes:

### Agent Intelligence & Reliability
- **Subagent orchestration**: Recovery semantics, trajectory visibility, background execution, parallel collaboration
- **Skill utilization**: Agent failing to invoke available custom skills/sub-agents autonomously
- **Self-awareness**: Agent lacks accurate knowledge of CLI flags, hotkeys, and execution modes

### Developer Experience
- **Token efficiency**: "Tactful Extraction" for surgical code reads; AST-aware operations to reduce context bloat
- **Task persistence**: File-based todo tracking to survive session resets
- **Interactive command handling**: Agent hangs on interactive prompts (vite, npm init, etc.)

### Security & Sandboxing
- **Zero-dependency OS sandboxing**: Leverage model's native bash affinity
- **Destructive operation guardrails**: Discourage dangerous git/DB operations
- **MCP security hardening**: Token exfiltration prevention, host allowlisting

### Browser Agent
- **Wayland compatibility**: Complete failure on modern Linux
- **Session recovery**: Automatic takeover on locked profiles
- **Settings propagation**: Configuration overrides not respected

---

## 6. Developer Pain Points

The community's most recurring frustrations:

| Pain Point | Frequency | Impact |
|------------|-----------|--------|
| **Agent hangs indefinitely** | High | Blocks entire workflow; hour+ waits before cancellation |
| **Subagent context loss** | High | Debug reports missing critical diagnostic info |
| **Interactive prompts block** | Medium | Cannot automate project scaffolding |
| **Settings.json ignored** | Medium | Configuration inconsistency across agents |
| **Tmp file scatter** | Medium | Workspace pollution requires manual cleanup |
| **Skills unused** | Medium | Custom tooling investment wasted |
| **Large file context bloat** | Medium | Token costs and degraded responses |

### Community Calls to Action
- **Help wanted** on [#30700](https://github.com/google-gemini/gemini-cli/pull/30700), [#30590](https://github.com/google-gemini/gemini-cli/pull/30590), [#30587](https://github.com/google-gemini/gemini-cli/pull/30587)
- Contributors with Wayland/GNOME experience needed for [#21983](https://github.com/google-gemini/gemini-cli/issues/21983)
- Eval infrastructure volunteers wanted for subagent performance tracking ([#22601](https://github.com/google-gemini/gemini-cli/issues/22601))

---

*Digest generated from GitHub data. All links point to public issues/PRs.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

<think>The user wants me to generate a GitHub Copilot CLI community digest for 2026-12-09 based on the provided GitHub data. Let me analyze the data and create a structured digest following the requested format.

Let me organize the data:

**Releases (last 24h):**
- v1.0.124-3: Improved filesystem rules for sandbox across platforms, fixed chat input availability
- v1.0.124-2: Voice dictation for free-text prompts, assistant notes in timeline, custom model label
- v1.0.124-1: Voice language setting, 20 MiB image limit
- v1.0.124-0: Platform-specific sandbox filesystem rules, OAuth for MCP servers, Computer Use on Linux
- v1.0.123: Skill budget warning, programmatic tool calling opt-in

**Issues (top 30 by comment count):**
1. #1733 - Paste not working in terminal (10 comments, closed)
2. #2165 - Ubuntu keychain support broken (9 comments, open)
3. #4805 - Session lock files not reclaimed (8 comments, open)
4. #5452 - MCP OAuth blocks paste (3 comments, open)
5. #5137 - Expand thoughts by default (3 comments, closed)
6. #5699 - Classic transcript opt-in (2 comments, open)
7. #5095 - Long path handling (2 comments, open)
8. #3772 - Authenticated MCP registry reads (2 comments, open)
9. #4999 - Enterprise MCP registry search (2 comments, open)
10. #4454 - --max-autopilot-continues persistable (2 comments, open)
11. #5619 - Certificate AKI extension (2 comments, closed)
12. #5521 - Perforce wildcards misclassified (2 comments, closed)


13. #4961 - Theme follows OS (2 comments, closed)
14. #2959 - Expand timeline by default (2 comments, closed)
15. #2623 - Condensed timeline option (2 comments, closed)
16. #4818 - Remote MCP servers failed after clear (2 comments, closed)
17. #4374 - /mcp search fails with Azure DevOps (2 comments, open)
18. #5591 - Credential Manager flooding (2 comments, open)
19. #5712 - VS Code workspace trust for MCP (1 comment, open)
20. #5707 - Scheduled task exit

Several issues have been resolved including theme rendering, timeline expansion options, and MCP server reconnection problems. The open issues remain focused on platform-specific challenges like Ubuntu keychain integration, session management with lock files, MCP authentication blocking clipboard operations, and Azure DevOps search functionality. A new issue appeared around VS Code workspace trust for MCP and scheduled task exit codes.

Additional issues cover Windows long path handling, credential management overflow on that platform, and various other platform-specific bugs. Recent pull requests include a merge request and devcontainer configuration work. Notable patterns emerging are problems with clipboard operations across different contexts, authentication friction points especially around OAuth flows, MCP server lifecycle management, session persistence challenges, enterprise configuration gaps, sandboxing complications particularly on Windows, accessibility concerns including theming and keyboard controls, and feature requests for expanded telemetry and timeline management options.
</think>


# GitHub Copilot CLI Community Digest — 2026-12-09

---

## 1. Today's Highlights

The Copilot CLI team shipped a rapid succession of four micro-releases (v1.0.124-0 through v1.0.124-3), introducing platform-specific sandbox filesystem rules, voice dictation support, and Computer Use on Linux. Meanwhile, the community is grappling with persistent clipboard and keyboard input regressions in terminal sessions, as well as growing frustration over MCP OAuth flows that block paste operations on Windows.

---

## 2. Releases

| Version | Date | Key Changes |
|---------|------|-------------|
| **v1.0.124-3** | 2026-12-09 | `/sandbox` now displays and edits filesystem rules per-target OS without affecting other platforms; fixed chat input unavailability after approved project extension recovery. |
| **v1.0.124-2** | 2026-12-09 | Voice dictation answers free-text prompts when Copilot asks questions; assistant notes surface directly in the concise timeline; new `COPILOT_BLIND_MODEL_LABEL` for custom model labels. |
| **v1.0.124-1** | 2026-12-09 | `voice.language` setting for dictation language targeting; image preview limit raised from 10 MiB to 20 MiB; fixed search progress labels and `/share` folder naming. |
| **v1.0.124-0** | 2026-12-09 | Platform-specific sandbox rules via `sandbox.userPolicy.filesystem.platforms`; OAuth scopes for remote MCP servers without explicit client ID; **Computer Use now available on Linux**. |
| **v1.0.123** | 2026-12-08 | CLI warns when skill info is truncated due to `SKILL_CHAR_BUDGET`; programmatic tool calling is now opt-in in `/settings`. |

---

## 3. Hot Issues

### 🔴 High-Impact / High-Engagement

**1. Paste broken in GitHub Copilot Terminal** — [#1733](https://github.com/github/copilot-cli/issues/1733) *(Closed, 10 👍)*
Users on PowerShell and CMD cannot paste; right-click inserts garbage. Affects day-to-day productivity across Windows environments. Closed as resolved.

**2. Ubuntu keychain support is broken** — [#2165](https://github.com/github/copilot-cli/issues/2165) *(Open, 24 👍)*
`secret-tool` dependency is missing from documentation, causing silent auth failures on Ubuntu. High impact for Linux developers relying on keychain-based credential storage. 9 comments and growing.

**3. Session lock files leave sessions unrevivable** — [#4805](https://github.com/github/copilot-cli/issues/4805) *(Open, 8 comments)*
A stale `inuse.<pid>.lock` from a crashed host is never reclaimed, rendering saved sessions inaccessible even though session data is intact. Affects users who rely on session resumption.

**4. MCP OAuth native broker blocks paste on Windows** — [#5452](https://github.com/github/copilot-cli/issues/5452) *(Open, 3 comments)*
The Microsoft account broker window (OneAuth) for Entra-backed MCP servers completely disables copy/paste, preventing password entry. Forces users to manually type credentials.

**5. Classic transcript removal** — [#5699](https://github.com/github/copilot-cli/issues/5699) *(Open, 3 👍)*
v1.0.120 removed the classic transcript; users want it back as an opt-in since the concise mode hides reasoning and tool call details. Gaining traction with 3 👍 in 2 days.

### 🟡 Feature Requests with Traction

**6. Authenticated MCP registry reads for enterprises** — [#3772](https://github.com/github/copilot-cli/issues/3772) *(Open, 6 👍)*
Enterprises using Azure API Center as an MCP registry are forced to expose it anonymously. Authentication support is a blocker for regulated environments.

**7. `/mcp search` fails with Azure DevOps remotes** — [#4374](https://github.com/github/copilot-cli/issues/4374) *(Open, 6 👍)*
`/mcp search` returns 400 Bad Request in any repo with an Azure DevOps git remote, breaking MCP discovery for hybrid environments.

**8. `--max-autopilot-continues` not persistable** — [#4454](https://github.com/github/copilot-cli/issues/4454) *(Open, 2 comments)*
Launch-flag-only control with no settings key, env var, or mid-session adjustment via `/limits`. Limits adoption of autopilot for long-running tasks.

**9. Credential Manager flooding on Windows** — [#5591](https://github.com/github/copilot-cli/issues/5591) *(Open, 2 comments)*
CLI accumulates hundreds of `copilot-mcp-oauth` entries in Windows Credential Manager, eventually causing `CredWrite` error 8 and blocking other applications entirely.

**10. VS Code workspace trust skips MCP server loading** — [#5712](https://github.com/github/copilot-cli/issues/5712) *(Open, 1 comment)*
Trusted VS Code workspace is counted as trusted by CLI, but workspace MCP servers (`.mcp.json`) are skipped with "folder is not trusted," preventing MCP server loading from VS Code integrated terminal.

---

## 4. Key PR Progress

| PR | Author | Summary |
|----|--------|---------|
| [#4355](https://github.com/github/copilot-cli/pull/4355) | XavierMP14 | Merge PR — open since August, purpose not summarized in data. |
| [#5710](https://github.com/github/copilot-cli/pull/5710) | XavierMP14 | Adds initial devcontainer configuration for local development environments. |

*Note: PR activity is low today with only 2 open PRs in the last 24 hours.*

---

## 5. Feature Request Trends

Aggregating across all open Issues and PRs, the following themes dominate the community's wishlist:

| Theme | Frequency | Notable Issues |
|-------|-----------|----------------|
| **MCP (Model Context Protocol) improvements** | High | Authenticated registry reads (#3772), enterprise registry search (#4999), OAuth flow UX (#5452), remote server lifecycle (#4818), VS Code workspace trust (#5712) |
| **Terminal input / clipboard reliability** | High | Paste in terminal (#1733), Ctrl+V in free-text answers (#5711), permission prompt Enter key (#5713), voice dictation language targeting (#5710 PR) |
| **Session and state management** | Medium | Lock file reclamation (#4805), session resumption (#4818), `--max-autopilot-continues` persistability (#4454), queued messages visibility (#5706) |
| **Enterprise / multi-platform configuration** | Medium | Platform-specific sandbox rules (shipped in v1.0.124-0), long path handling on Windows (#5095), Perforce depot wildcard classification (#5521) |
| **UI/UX and accessibility** | Medium | Classic transcript opt-in (#5699), timeline expansion defaults (#2959, #5137), OS theme vs. terminal theme mismatch (#4961), thinking blocks display (#5714) |
| **Agent capabilities** | Low | Custom notifications via desktop app (#5715), calendar event management (#5708, #5709), context memory visibility (#5706) |

---

## 6. Developer Pain Points

The following frustrations are recurring or high-frequency across the issue tracker:

1. **Clipboard operations are unreliable** — Paste fails in terminal sessions, in OAuth broker windows, and in free-text answer fields. This is the single most reported interaction regression.

2. **MCP OAuth flows are a friction point** — The native Microsoft broker on Windows blocks fundamental operations (copy/paste), while unauthenticated registry reads create security concerns for enterprise users.

3. **Session lifecycle bugs** — Lock files not being reclaimed, remote MCP servers failing after `/clear`, and session metadata API errors when Copilot Memory is loaded indicate fragile session state management.

4. **Enterprise MCP registry gaps** — Search fails in Azure DevOps repos, results show only public catalog entries, and no authentication options create a fragmented experience for enterprise developers.

5. **Configuration lacks persistence** — Many controls (e.g., `--max-autopilot-continues`, timeline expansion defaults) are launch-flag-only with no way to persist or adjust them mid-session, reducing ergonomic utility.

6. **Windows-specific headless failures** — Sandbox mode exits with `0xC0000142` in scheduled tasks, long paths (>256 chars) are rejected in non-interactive runs, and Credential Manager grows unbounded.

7. **Theming inconsistencies** — The CLI follows OS app theme instead of terminal background on Windows, making text unreadable after mid-session theme switches.

---

*Digest generated from GitHub Copilot CLI data — 2026-12-09*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

<think>The user wants me to generate an OpenCode community digest for 2026-12-09 based on the GitHub data provided. Let me analyze the data and structure it according to the requested format.

Let me organize the information:

**Releases:**
- v2.5.0 - Remote MCP servers now share one connection per remote instead of per directory, plus `pool: false` option
- cli-rs-v0.1.0-preview.3, .2, .1 - New Rust-based terminal client (opencode-native) preview releases

**Top Issues by comment count:**
1. #45278 [OPEN] Payment Declined After 3 Months - 52 comments
2. #40993 [CLOSED] Support Agent Plugins standard - 23 comments
3. #45442 [OPEN] Subagent infinite loop - 13 comments
4. #53955 [OPEN] Agent making edits in plan mode - 13 comments
5. #68605 [OPEN] Renderer freeze Windows - 10 comments
6. #65993 [CLOSED] TUI queued message stays rendered - 6 comments
7. #66389 [CLOSED] v1→v2 session migration issue - 6 comments
8. #53433 [OPEN] Tool calls have no timeout - 5 comments
9. #69315 [OPEN] cli pair --remote fails - 4 comments
10. #68563 [OPEN] Auto-compaction livelock - 4 comments
11. #68565 [OPEN] Approval steals focus - 4 comments
12. #67553 [CLOSED] Session restart uses wrong model - 4 comments
13. #69057 [OPEN] Terminal input invisible light theme - 3 comments
14. #69323 [OPEN] TUI native closing tab recreates - 3 comments
15. #69311 [OPEN] Stale time.idle in API - 3 comments


16. #59820 [OPEN] OAuth no offline access - 3 comments
17. #67356 [CLOSED] V1 name fork issue - 3 comments
18. #65822 [OPEN] Unknown tool name replay - 3 comments
19. #67437 [OPEN] Permission prompt message not displayed - 3 comments
20. #67104 [OPEN] Model catalog fetch timeout - 3 comments

I need to filter for the most impactful issues. The OAuth offline access problem, session migration failures, and model catalog timeouts represent significant friction points for users. These three issues affect core functionality around authentication, session persistence, and model availability.

The tool timeout, auto-compaction problems, and infinite loop scenarios are critical stability concerns. Approval focus stealing and permission display issues impact usability. The tab recreation bug and light theme visibility problems create poor user experience.

Several PRs are addressing these gaps: a new plugin system for secrets management, documentation corrections, user-agent header fixes, scroll behavior improvements, plugin loading for special paths, Claude Code discovery, tab state preservation, composer focus handling, provider initialization, and Claude Agent migration to the Anthropic provider.

There's also work on whitespace handling in edit missHints, a new mux-v1 binary channel, search functionality improvements, default step limits for agents, npm handling for git dependencies, and removal of the deprecated Tidepool Alpha Free model. I'll prioritize the most impactful changes for the digest—v2.5.0's connection pooling for remote MCP servers, the opencode-native preview release, and the new Gimble secretless proxy plugin. For the issues, I'm highlighting payment processing failures affecting subscriber retention, feature gaps like Agent Plugins support and tool timeout configuration, and critical stability problems including subagent infinite loops and plan mode execution violations. The PRs demonstrate active work on UX refinements like scroll behavior and focus management, infrastructure improvements around plugin resolution and provider initialization, and feature expansion through mux-v1 and enhanced Claude integration.

The community's main concerns cluster around session reliability—particularly infinite loops, subagent management, and session state handling—as well as MCP integration challenges including OAuth flows, connection pooling, and plugin loading with special character support. There's also significant demand for more granular tool control, improved model catalog reliability, and better session recovery mechanisms.

Platform-specific problems are emerging on Windows, particularly with renderer freezes and light theme compatibility, while TUI stability issues like focus stealing and permission prompts need attention. A payment processing issue (#45278) is generating substantial community discussion despite being unrelated to the codebase itself.
</think>


# OpenCode Community Digest — 2026-12-09

## Today's Highlights

OpenCode v2.5.0 ships connection pooling for remote MCP servers, dramatically reducing connection overhead for multi-directory workflows. A new Rust-based `opencode-native` terminal client enters its third preview release (v0.1.0-preview.3), offering a lightweight alternative to the Electron-based TUI. The community addresses persistent pain points including infinite loop protection, focus-stealing permission prompts, and model catalog fetch reliability.

---

## Releases

### v2.5.0
Remote MCP servers now share a single connection across all open directories instead of opening one per directory. This resolves the "hundreds of connections" scenario that users with many directories open encountered. Opt out per server with `pool: false`.

- [anomalyco/opencode#68977](https://github.com/anomalyco/opencode/issues/68977)

### opencode-native v0.1.0-preview.1 / .2 / .3
A new terminal client for OpenCode, written in Rust, now in its third preview. It mirrors the `opencode` TUI experience and bundles the same server binary. Builds are available for Linux x64, macOS, Windows, and Linux arm64. Report issues and note the client as `opencode-native`.

---

## Hot Issues

| # | Issue | Why It Matters | Comments |
|---|-------|----------------|----------|
| **#45278** | [Payment Declined After 3 Months](https://github.com/anomalyco/opencode/issues/45278) | Subscribers unexpectedly locked out despite valid payment methods—directly impacts revenue retention. 36 👍. | 52 |
| **#40993** | [Support Agent Plugins standard](https://github.com/anomalyco/opencode/issues/40993) *(closed)* | OpenCode gains compatibility with the vendor-neutral [agent-plugins.org](https://agent-plugins.org/specification) spec for bundling skills and MCP servers into portable plugins. | 23 |
| **#45442** | [Subagent infinite loop — 364 identical tool calls over 50 min](https://github.com/anomalyco/opencode/issues/45442) | A background subagent issued **364 identical `grep` calls** with no loop protection, burning tokens catastrophically. No guardrails exist. | 13 |
| **#53955** | [Agent making edits when in plan mode](https://github.com/anomalyco/opencode/issues/53955) | Plan mode—which should prevent execution—repeatedly violates protocol and applies destructive changes, creating a security and data-integrity risk. | 13 |
| **#68605** | [Renderer freeze on Windows — 7h hang, no logs](https://github.com/anomalyco/opencode/issues/68605) | Desktop client on Windows 11 hangs for hours with no diagnostic output, preceded by `destroyed-layer-target` errors. Critical reliability issue. | 10 |
| **#53433** | [Tool calls have no timeout — step hangs forever](https://github.com/anomalyco/opencode/issues/53433) | An unsettled tool call permanently wedges a session; only `session.interrupt` or a restart recovers it. User hit this ~15 times in two hours. | 5 |
| **#68563** | [Auto-compaction livelock — 23 compactions, 0 edits](https://github.com/anomalyco/opencode/issues/68563) | With a 64k-context model, auto-compaction re-reads the working set after every compaction, trapping the agent in a loop. | 4 |
| **#68565** | [Approval steals focus mid-typing](https://github.com/anomalyco/opencode/issues/68565) | A permission prompt arriving while a user types hijacks keystrokes, causing accidental "Allow Always" responses—a silent security concern. | 4 |
| **#67104** | [Model catalog fetch times out on slow connections](https://github.com/anomalyco/opencode/issues/67104) | A ~11.6 MB catalog with a hardcoded ~10s timeout blocks startup for ~21s on slow connections, blocking developer workflows. | 3 |
| **#69311** | [GET /api/session serves stale `time.idle`](https://github.com/anomalyco/opencode/issues/69311) | The session API returns `time.idle` that lags reality by 1.5+ hours, causing multi-agent schedulers to misjudge activity state. | 3 |

---

## Key PR Progress

| # | PR | What It Does |
|---|-----|--------------|
| **#69341** | [feat(plugins): Gimble secretless proxy & MCP plugin](https://github.com/anomalyco/opencode/pull/69341) | New opt-in plugin for [Gimble](https://gimble.app)—a Touch ID–gated secrets vault and host-pinned local proxy. |
| **#69326** | [feat(core): mux-v1 binary channel multiplexing](https://github.com/anomalyco/opencode/pull/69326) | Adds `mux-v1` binary channel multiplexing for machines, paired with a worker-side counterpart. |
| **#69229** | [feat(core): move Claude Agent into Anthropic provider](https://github.com/anomalyco/opencode/pull/69229) | Brings "Claude Agent" sign-in into the Anthropic provider, mirroring how ChatGPT sign-in is handled in OpenAI. |
| **#69321** | [feat(core): default agent step limit](https://github.com/anomalyco/opencode/pull/69321) | Agents now default to a 100-step limit; explicit `steps` still overrides. On the final step, tools are disabled and the model summarizes. |
| **#69328** | [fix(core): resolve ~/.local/bin for Claude Agent and WSL sidecar PATH](https://github.com/anomalyco/opencode/pull/69328) | Windows Desktop + WSL sidecar now resolves `~/.local/bin` for Claude Agent and WSL PATH, fixing install detection. |
| **#69320** | [fix(core): find native Claude Code installs outside PATH](https://github.com/anomalyco/opencode/pull/69320) | OpenCode can now detect native Claude Code installations even when `~/.local/bin` isn't in the server's PATH. |
| **#69330** | [fix(tui): keep composer focus when a prompt appears](https://github.com/anomalyco/opencode/pull/69330) | Permission/question prompts no longer steal keyboard focus from the composer mid-typing. Fixes #68565. |
| **#69335** | [fix(tui): load plugins under paths containing #](https://github.com/anomalyco/opencode/pull/69335) | TUI plugins under directories containing `#` (e.g. symlink paths) now load correctly. Fixes #68584. |
| **#69329** | [fix(cli): settle ACP catalog providers before first session](https://github.com/anomalyco/opencode/pull/69329) | Cold `opencode acp` now waits for providers that register after activation, preventing catalog misses. |
| **#69331** | [fix(app): persist tabs added during suspended transition](https://github.com/anomalyco/opencode/pull/69331) | Tabs added inside a Suspense-held `startTransition` are now correctly persisted across restarts. Fixes #68871. |

---

## Feature Request Trends

Analysis of open issues and PRs reveals these dominant feature directions:

1. **Agent Reliability & Loop Protection** — Multiple reports of infinite loops (subagents, auto-compaction), unbounded tool calls, and no step budgets. The new default 100-step limit (#69321) is a direct response; loop guards for subagents are still requested.

2. **MCP & Plugin Ecosystem** — Agent Plugins standard support (#40993) is now merged. OAuth offline access for Google MCP (#59820), plugin directory loading with special characters (#69335), and a new Gimble MCP plugin (#69341) show strong momentum here.

3. **Session & State Management** — Session restart model selection (#67553), `time.idle` staleness (#69311), subagent suspension (#69339), and tab persistence (#69331) indicate the session lifecycle is a recurring complexity.

4. **Tool Governance** — `read`/`edit` rules are bypassed by shell, MCP tools, and `--file` (#67050). Tool call timeouts (#53433) and unknown-tool-name replay (#65822) show gaps in tool-call lifecycle management.

5. **Cross-Platform Quality** — Windows renderer freezes (#68605), light-theme terminal visibility (#69057), and WSL PATH resolution (#69328) reflect ongoing platform-specific hardening needs.

---

## Developer Pain Points

- **Subagent & Background Task Control**: Interrupting a session does not stop its subagent tasks, which then survive service restarts (#66398). Sessions can enter permanent "ghost" suspended states (#69339).

- **Model Catalog Network Dependency**: Startup blocks for ~21s on slow connections due to a hardcoded timeout on an 11.6 MB catalog fetch (#67104)—a fragile dependency for developer tooling.

- **TUI Focus & Permission UX**: Permission prompts arriving mid-typing steal focus (#68565), and `permission.evaluate` hook messages never render (#67437), creating unpredictable security prompts.

- **Plugin Loading Fragility**: Plugins under paths with `#` or registered via `cli.json` fail on cold start with `EISDIR` (#68584), complicating plugin-based development workflows.

- **Payment & Subscription Issues**: The high-traffic #45278 (52 comments) signals that billing reliability is a trust-critical surface area for the managed service.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

<think>Let me analyze this GitHub data and create a structured digest for the Pi community on 2026-12-09.

Let me go through the data:

**Releases**: None in last 24h

**Issues** (24 total, last 24h):
- 3 OPEN issues (11127, 10702, 12208)
- 21 CLOSED issues (newest from 2026-12-09)
- Most active: #11127 (7 comments), #10702 (6 comments), #12208 (5 comments)
- New today: #12939, #12931, #12930, #12938, #12935, #12934, #12933, #12927


- 
Looking at the pull requests, I'm seeing 13 total with 5 still open and 8 closed. The open ones include credential lifecycle sharing and external sign-in features, while the closed ones cover model handling improvements, bug fixes around process locks on macOS, and OAuth fixes for Azure.

There are also a couple of interesting discussions happening - one about the Agent Client Protocol that seems to have decent traction, and another about building a durable multi-agent cluster on the pi-durable framework.

The main pain points I'm noticing are around cache warming, llama.cpp provider issues, JSON mode error handling, durability problems with sleep and compaction, OAuth token handling, and MCP connectivity. There are also some nice-to-have features like environment variable support in baseUrl, configurable sorting options, and an RPC reload command that would improve the developer experience.

On the model side, there's some work needed to support Google Vertex AI and rank different model sources properly, plus some fixes around duplicate models and credential lifecycle management across external accounts.

Looking at the latest pull requests, there's a lot of momentum around credential and sign-in flow improvements, MCP identity stamping, and fixes for JSON mode exit codes and process locks on macOS. I'm also seeing new untriaged issues today around sleep handling in pi-durable and OAuth refresh token rotation in the MCP integration.

The feature requests and discussions show interest in Agent Client Protocol support and multi-agent clustering, so I'll structure a concise digest highlighting these key developments without going overboard on detail.
</think>


# Pi Community Digest — 2026-12-09

---

## 1. Today's Highlights

The past 24 hours were a heavy triage and bug-fix cycle — **no new releases shipped**, but 21 issues and 8 PRs were closed across durability, MCP, and TUI components. Two new untriaged bugs landed today: a sleep-wake deadlock in `pi-durable` and an OAuth refresh-token loss in the MCP Notion integration. On the positive side, two new PRs (#12936, #12932) push the external-account plugin architecture forward with shared credential and sign-in flows.

---

## 2. Releases

No new releases in the last 24 hours.

---

## 3. Hot Issues

| # | Title | Status | Why it matters | Community reaction |
|---|-------|--------|----------------|-------------------|
| **#11127** | Allow configuring the idle cache-warming horizon | OPEN | Proposes a configurable TTL for idle cache warming (default 30 min) so users can align refresh timing with prompt-cache TTLs. Currently hard-coded, limiting multi-hour idle sessions. | 7 comments, 1 👍 — active discussion on the interaction between `cacheWarming: "idle"` and prompt-cache TTL alignment. |
| **#10702** | llama.cpp provider misses graded reasoning_effort and drops thinking on unload | OPEN | Two gaps in the built-in llama.cpp provider: graded effort is ignored and thinking content is lost on model unload after #9528. Affects users running local models with thinking support. | 6 comments, 3 👍 — considered a priority fix for local-model parity. |
| **#12208** | JSON mode exits successfully even after an agent error | OPEN | `pi --mode json` returns exit code 0 when the assistant message has `stopReason: "error"`, while text mode returns 1 for the same failure. Scripts wrapping pi cannot detect failed turns in JSON mode. | 5 comments — the fix landed in #12913 (see below) and this issue can likely be closed. |
| **#12939** | pi-durable: a sleep that comes due during a reconcile pass is never woken (no onWake) | CLOSED | `harness.wake()` returns `{ active: true }` with no `at` and `waitForIdle()` never resolves when a task's `until` fires during a reconcile pass. Critical durability regression. | 2 comments — new today, appears unfixed / awaiting triage label. |
| **#12931** | MCP OAuth: rotated refresh token lost when a short-lived RPC process is killed mid-refresh | CLOSED | Notion rotates its refresh token on every use; if pi's RPC subprocess (started every 30 min) is SIGKILLed mid-refresh, Notion revokes the grant entirely. Users lose MCP access silently. | 2 comments — new today; requires atomic token persistence or retry guard. |
| **#12938** | fullscreen: ctx.ui.onTerminalInput never receives focus events | CLOSED | With `tuiMode: "fullscreen"`, `\x1b[I` / `\x1b[O` focus events are no longer delivered to extensions relying on `ctx.ui.onTerminalInput`. Breaks tab-badge clearing extensions. | 1 comment — TUI focus routing regression in fullscreen mode. |
| **#12935** | pi-durable: a length stop below maxTokens settles as done instead of compacting and retrying | CLOSED | When a model stops early due to context pressure (far below `maxTokens`), the run is marked `done` instead of triggering compaction/retry via `isRecoverableLength`. OpenAI reasoning models can return just a reasoning item with no text or tool calls. | 1 comment — core durability recovery loop issue. |
| **#12933** | Multi-line paste submits the prompt in iTerm2 with tmux 3.7c | CLOSED | Pasting two lines with Cmd+V in iTerm2 + tmux 3.7c submits the prompt without pressing Enter. Similar to historical issue #2376. Reproducible; Codex/Claude Code are unaffected in the same setup. | 1 comment — terminal input handling edge case. |
| **#12927** | RPC prompt response blocks on pre-run auto-compaction (RpcClient times out at 30s) | CLOSED | `RpcClient.prompt()` times out at 30 s when an idle session is still auto-compacting; large contexts can take 60+ seconds. Callers get a timeout error even though Pi is already working. | 1 comment — RPC reliability issue for CI/CD integrations. |
| **#12928** | auto-compaction fails after switching to a smaller-context model | CLOSED | After switching from a large-context (1M) to a smaller-context (200k) model, both auto-compaction and `/compact` permanently fail with `400 prompt is too long` because `generateSummary()` serializes the full history into one request. | 1 comment — cross-model context migration regression. |

---

## 4. Key PR Progress

| # | Title | Status | What it does |
|---|-------|--------|-------------|
| **#12936** | feat(p4): share credential lifecycle across external account plugins | **OPEN** | Extracts credential replacement and refresh coordination into shared logic so external-account plugins can retain their own account records without duplicating lifecycle code. |
| **#12932** | feat(p4): share external sign-in flows across plugins | **OPEN** | Extracts shared sign-in server-side interaction and page UI so account plugins can reuse the same flows as model providers (Google Workspace, Microsoft Workspace, native MCP). |
| **#12929** | feat(mcp,coding-agent): stamp the calling agent identity on every MCP call | CLOSED | Embeds the calling agent's identity in every MCP call, enabling MCP servers to attribute requests correctly. |
| **#12925** | feat(p4,chord,durable): rename p4's names to pi | CLOSED | p4 is rebranded as pi: built-in plugins (`pi.notes`), kinds, interfaces, views, routes, stores, registries, and agent tool names (`pi__notes__notes__add`, `pi__things__workspace__things`) are renamed. The `p4` command, package, and `~/.p4/` remain unchanged. |
| **#12926** | feat(ai,tui,coding-agent): rank and label models; list llama.cpp presets above cache copies and drafts | CLOSED | Fixes the `/model` list so llama.cpp router no longer lists HuggingFace cache downloads a second time when a preset uses `hf-repo`/`hf-repo-draft`. Adds model ranking and labeling in the picker. |
| **#12923** | fix(p4): a refused sign-in link in a browser still signed in says so and offers Continue to Pi | CLOSED | Shows a distinct page when someone re-opens an expired/invalidated sign-in link (bookmark or old chat message) instead of silently opening Pi. Covers owner links and invite links. |
| **#12913** | fix(coding-agent): exit non-zero on a failed final turn in json mode | CLOSED | `pi --mode json` now computes exit code from the final assistant message (matching text mode) for error, abort, and output-token-limit stops. Fixes the issue tracked in #12208. |
| **#12635** | fix(chord,p4): process locks on macOS and the BSDs are kernel locks that end with their holder | CLOSED | On macOS/BSD, Chord process locks are socket files in `$TMPDIR`; a SIGKILL'd holder leaves the file behind, causing all future lock attempts to hang. Switches to kernel-level advisory locks. |
| **#12900** | feat(p4): import provider logins from env and pi 1.0 | CLOSED | New built-in plugin `p4.login-import`: a card on the home screen that detects model-provider API keys on the machine and lets the owner import selected ones. |
| **#12902** | feat: /model filter out repeats and draft models | CLOSED | `/model` now filters out draft models and duplicate entries from already-written presets, improving the picker clarity. |
| **#11371** | feat(ai): serve Claude models on Google Vertex AI | **OPEN** | Adds 13 non-deprecated Claude models via Vertex AI's Anthropic Messages API (e.g., `claude-opus-4-8@default`). Reuses the Anthropic Messages implementation with a `fetch` wrapper. |
| **#12808** | examples: add a models-metadata extension | **OPEN** | Adds an example extension `models-metadata` under `packages/coding-agent/examples/extensions/` with a `models_metadata` tool and `/models-metadata <file>` command for validating model facts documents. |

---

## 5. Hot Discussions

### Ideas & Proposals
- **[#4444](https://github.com/earendil-works/pi/discussions/4444) — Supporting the Agent Client Protocol (ACP)** *(5 comments, 58 👍)*  
  Proposes adopting the standard [Agent Client Protocol](https://agentclientprotocol.com/) as an alternative to pi's proprietary RPC mode, so editors can integrate without pi-specific client code. High community interest — strongest positive reaction of any recent discussion.

- **[#12906](https://github.com/earendil-works/pi/discussions/12906) — I built a durable multi-agent cluster on pi-durable** *(0 comments, 1 👍)*  
  A "show and tell" describing a days-long internal audit engagement using `pi-durable` to run hundreds of agents, each with its own context, managed by a hand-rolled scheduler built on top of pi's durability primitives.

---

## 6. Feature Request Trends

Aggregating open issues and discussion sentiment, the following directions see the strongest demand:

| Theme | Representative issues | Notes |
|-------|-----------------------|-------|
| **Cache & context tuning** | #11127 (configurable cache-warming horizon) | Users want fine-grained control over background refresh cycles |
| **Local model parity** | #10702 (llama.cpp thinking/reasoning support) | Graded effort and thinking-content handling for llama.cpp remain incomplete |
| **Cross-model context** | #12928, #12914 (auto-compaction on model switch) | Switching from large to small context windows breaks compaction; needs multi-request summarization |
| **Durability robustness** | #12939, #12935 (sleep wake, length-stop recovery) | Several gaps in the `isRecoverableLength` / reconcile-pass paths |
| **Environment-driven config** | #12924 (env vars in `baseUrl`) | `baseUrl` should support `$NAME` / `${NAME}` like `apiKey` already does |
| **MCP reliability** | #12931 (OAuth token rotation), #12915 (restricted port) | MCP OAuth and transport edge cases are a growing pain point |
| **TUI consistency** | #12930 (persist /resume sort), #12938 (fullscreen focus) | Picker defaults and focus-event routing need polish |

---

## 7. Developer Pain Points

The most recurring frustrations in the past 24 hours of activity cluster around three areas:

1. **Compaction and context migration**: Several bugs (both new and longstanding) involve compaction failing after model switches, compaction timing out in RPC mode, and length-stops being treated as terminal rather than recoverable. These collectively point to a fragile interaction between context management and durability.

2. **OAuth / token lifecycle under MCP**: The Notion refresh-token rotation issue and the Azure OAuth refresh bug both reflect that short-lived subprocess invocations (`pi --mode rpc`) are not safe environments for multi-step token exchanges. Atomic token persistence or a daemon-mode guard is the missing piece.

3. **Fullscreen / terminal focus regressions**: The `tuiMode: "fullscreen"` change silently broke focus-event delivery for any extension relying on `ctx.ui.onTerminalInput`. This signals that the fullscreen rendering path needs a regression test suite for terminal input events.

---

*End of digest — generated 2026-12-09. Data sourced from `earendil-works/pi` GitHub activity.*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

<think>The user wants me to generate a Qwen Code community digest for 2026-12-09 based on the provided GitHub data. Let me analyze the data and create a structured digest following the specified format.

Let me organize the information:

**Releases:**
- v0.29.7 - Hosted Hook inputs chunking, ephemeral runner manager for remote Docker
- v0.29.7-preview.0 - Preview release
- v0.29.6-nightly.20261208.833e2a4b - Nightly build
- sdk-typescript-v0.1.48 - Bundles CLI 0.29.7

**Issues (Hot):**
Looking at comment counts and priority:
1. #18258 - Main CI failed, Managed Agent gate (256 comments) - P1
2. #18342 - E2E Tests failed (252 comments) - P1
3. #18264 - Qwen Code CI failed (135 comments) - P1
4. #18252 - E2E Tests cron tools failed (127 comments) - P1
5. #18288 - Managed Agent gate failed (58 comments)
6. #19232 - Stop losing settled Hosted Turns (33 comments) - P2, in-progress
7. #18408 - Nightly CodeQL scan did not finish (13 comments)
8. #19126 - Qwen Code CI failed check-failsafe-reports (13 comments) - CLOSED
9. #16332 - Oracle Cloud Infrastructure provider preset (9 comments) - P3
10. #19532 - UI test failed (8 comments)
11. #18998 - CI pipeline speed optimization tracking (8 comments) - P2
12. #18601 - Arch Linux packaging issue (8 comments) - P3
13. #18890 - Google/Gemini subscription login (7 comments) - P2


14. #19162 - ACP session model advertising (5 comments) - P2
15. #19580 - Hosted Sessions reopening failures (4 comments) - P2
16. #19435 - OpenAI streaming text drop (4 comments) - P2
17. #19272 - Sandbox exit 0 on error (4 comments) - P2
18. #19309 - Session restore rebuild index (4 comments) - CLOSED
19. #19414 - MCP approval gate bypass (3 comments) - P1 Security
20. #19273 - qwen mcp add empty command (3 comments) - P2

**Key Issues to Focus On:**

Several high-priority bugs are dominating the conversation. The CI pipeline is experiencing widespread failures across multiple test suites, with Managed Agent and E2E tests particularly affected—some issues have accumulated over 250 comments. A critical security vulnerability (#19414) involves potential MCP approval gate bypasses. There's also a performance concern around Hosted Sessions reopening, plus streaming text delivery problems with OpenAI-compatible providers. The team is actively working on optimizing CI pipeline speed and implementing Oracle Cloud Infrastructure provider support.

**Recent PRs:**
- #19568 - Stop shipping export renderer in npm tarball
- #19571 - Deduplicate depth-1 key walk in session scanner
- #19620 - Retire session-scan helper after SIGKILL exits
- #19657 - Web Shell message transcript styling
- #19609 - Caching for high-frequency polling endpoints
- #19642 - Hooks for tool calls with "if" rule matching
- #19535 - Abort SSE streams on clear/switch
- #19612 - Accelerate cold-session artifact scanning with SIMD
- #19545 - Per-case temp-dir overhead optimization
- #19589 - Cumulative streaming delta normalization opt-in
- #19614 - Reclaim empty project and temp hash directories (CLOSED)
- #19624 - Stream large session exports through native projection
- #19655 - Aggregate steady-state 304 polling
- #19616 - Serve stale daemon update status
- #19648 - Preserve comment freshness timestamp (CLOSED)
- #19651 - Reuse fresh compiled mod worker
- #16799 - OpenTUI clipboard and paste support
- #19591 - Preserve scoped registry tarballs
- #19510 - Exempt channel_loop from wildcard MCP exclusion
- #19617 - Incremental append indexing and compact projections

**Feature Request Trends:**
1. Provider integration expansion (OCI, Google/Gemini)
2. MCP improvements and refinements
3. CI pipeline performance and reliability
4. Session management and restoration capabilities
5. Web Shell feature development
6. Cross-platform compatibility (Linux, Windows)
7. Hook system enhancements
8. Performance optimization across multiple components

**Developer Pain Points:**
The CI infrastructure is struggling with stability and execution speed. Session handling needs work around restoration and state management. MCP configuration gaps exist, particularly around approval workflows and exclusion patterns. Sandbox environments have issues with exit code handling and startup reliability. Streaming operations aren't behaving consistently across different provider implementations. Cross-platform support requires attention, especially for Arch Linux. The CLI could be more resilient when encountering unknown flags or invalid inputs.
</think>


# Qwen Code Community Digest

**Date:** 2026-12-09
**Repository:** [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

---

## Today's Highlights

The v0.29.7 stable release shipped with critical fixes for Hosted Hook input handling (chunking payloads above 60 KiB within an 8 MiB budget) and remote Docker daemon support in the ephemeral runner manager. The community continues to grapple with CI instability—multiple gate failures across Managed Agent and E2E test suites have accumulated 250+ comments each, prompting ongoing investigation. On the performance front, multiple PRs targeting session scanning acceleration (SIMD validation, incremental indexing) and polling endpoint caching signal significant infrastructure improvements landing this cycle.

---

## Releases

### v0.29.7 (Stable)
**Release:** [v0.29.7](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.7)

- **Hosted Hook input chunking:** Inputs exceeding 60 KiB are now chunked or externally referenced, with combined snapshots capped at 8 MiB ([#19393](https://github.com/QwenLM/qwen-code/pull/19393))
- **Ephemeral runner manager:** Added support for controlling a remote Docker daemon
- **SDK bundle:** TypeScript SDK v0.1.48 now bundles CLI 0.29.7

### v0.29.7-preview.0
**Release:** [v0.29.7-preview.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.7-preview.0)

Preview build for validation ahead of stable release.

### v0.29.6-nightly.20261208
**Release:** [v0.29.6-nightly.20261208.833e2a4b](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.6-nightly.20261208.833e2a4b)

- **Cold catalog hardening:** Improved sidecar retry logic, ETag miss handling, and completed cache-key/LRU test coverage ([#wenshao](https://github.com/QwenLM/qwen-code/pull/))

---

## Hot Issues

### 1. [Managed Agent gate failures — HostedMonitorRunFaultGatesIT](https://github.com/QwenLM/qwen-code/issues/18258)
**Comments:** 256 | **Priority:** P1 | **Status:** needs-triage

The Main CI Managed Agent gate continues to fail on HostedMonitorRunFaultGatesIT tests across MySQL 8.4/Java 21 environments. This is the highest-traffic issue in the tracker, indicating systemic instability in hosted session fault injection testing. The community is actively debugging the fault gate behavior.

### 2. [E2E Tests failure — no test identified](https://github.com/QwenLM/qwen-code/issues/18342)
**Comments:** 252 | **Priority:** P1 | **Status:** needs-triage

Generic E2E test suite failure blocking merges. The lack of test identification makes root cause analysis challenging, and the issue has attracted significant community attention as it gates all PR progress.

### 3. [Qwen Code CI failure — check-failsafe-reports](https://github.com/QwenLM/qwen-code/issues/19126)
**Comments:** 13 | **Status:** CLOSED

Failsafe report verification tests failed in the Qwen Code CI pipeline. Closed after confirming the main branch advanced past the failure head.

### 4. [Streaming delta text drop — OpenAI-compatible providers](https://github.com/QwenLM/qwen-code/issues/19435)
**Comments:** 4 | **Priority:** P2 | **Category:** Core

**Critical bug:** When using OpenAI-compatible providers with incremental `delta.content` chunks, text at the start of responses is silently dropped (e.g., "1", "10", " days" renders as "10 days"). This affects v0.29.6 and v0.29.4. A fix making cumulative streaming delta normalization opt-in is under review ([#19589](https://github.com/QwenLM/qwen-code/pull/19589)).

### 5. [Hosted Turns dispatch backlog leak](https://github.com/QwenLM/qwen-code/issues/19232)
**Comments:** 33 | **Priority:** P2 | **Status:** in-progress

Proposal to stop losing settled Hosted Turns and shrink the resident dispatch backlog. Follow-up to #19230's measurement work. This is a significant architectural issue affecting session reliability under load.

### 6. [Hosted Sessions fail on mass reopen](https://github.com/QwenLM/qwen-code/issues/19580)
**Comments:** 4 | **Priority:** P2 | **Category:** managed-agent-server

After ~10 minutes idle, Hosted Sessions suspend and require reopening. In cloud runs where many sessions had suspended, over half of Turns failed instead of waiting. This is a race condition in the reopen handshake under concurrent load.

### 7. [MCP approval gate bypass via subagent definitions](https://github.com/QwenLM/qwen-code/issues/19414)
**Comments:** 3 | **Priority:** P1 | **Security**

**Security issue:** Project-level subagent definitions (`.qwen/agents/*.md`) can declare `mcpServers` that bypass the MCP approval gate. For `type: stdio` servers, the approval flow is circumvented—a serious security concern requiring immediate attention.

### 8. [Sandbox startup errors exit 0](https://github.com/QwenLM/qwen-code/issues/19272)
**Comments:** 4 | **Priority:** P2 | **Category:** CLI

When sandbox setup fails at startup, Qwen Code prints an error but exits with code 0. CI jobs and scripts checking exit codes incorrectly assume success, leading to silent failures.

### 9. [CI pipeline speed optimization tracking](https://github.com/QwenLM/qwen-code/issues/18998)
**Comments:** 8 | **Priority:** P2 | **Scope:** CI/CD

Tracking issue for PR validation pipeline optimization. Current CI time is 45-50 minutes; the goal is significant reduction through test suite restructuring, build caching, and workflow hygiene improvements.

### 10. [session/cd rejects legitimate `..` prefixed directories](https://github.com/QwenLM/qwen-code/issues/19588)
**Comments:** 3 | **Priority:** P3 | **Category:** CLI

The containment check uses `rel.startsWith('..')` to detect escape attempts, causing false rejections for legitimate workspace directories starting with `..` (e.g., `..config`). This is a fails-closed bug affecting path handling.

---

## Key PR Progress

### 1. [perf(core): Accelerate cold-session artifact scanning with SIMD](https://github.com/QwenLM/qwen-code/pull/19612)
**Author:** wenshao | **Status:** OPEN

Replaces the generic multi-pass line parser with a single-pass, RFC 8259/RFC 3629 compliant streaming validator using SIMD operations. Dramatically reduces per-record heap allocations during cold session artifact library scanning.

### 2. [feat(hooks): Conditional tool call execution via "if" rules](https://github.com/QwenLM/qwen-code/pull/19642)
**Author:** qqqys | **Status:** OPEN

Command, HTTP, and prompt hooks can now specify an `if` field with a permission rule (e.g., `"Bash(rm *)"` or `"Edit(src/**)"`). Hooks execute only for matching tool calls across PreToolUse, PostToolUse, PostToolUseFailure, PermissionRequest, and PermissionDenied events.

### 3. [perf(serve): Caching and async reads for high-frequency polling](https://github.com/QwenLM/qwen-code/pull/19609)
**Author:** wenshao | **Status:** OPEN

Adds fingerprint-validated caching, single-flight request coalescing, and non-blocking async file reads across three high-frequency daemon surfaces: git ignore batch lookup, working directory validation, and session catalog polling.

### 4. [perf(core,serve): Stream large session exports via native projection](https://github.com/QwenLM/qwen-code/pull/19624)
**Author:** wenshao | **Status:** OPEN (in-review)

Introduces a streaming native projection pass and chunked HTTP delivery for large session exports across HTML, Markdown, JSON, and JSONL formats. The JavaScript pipeline remains authoritative for formatting; the native path handles delivery.

### 5. [perf(core,serve): Incremental append indexing and compact projections](https://github.com/QwenLM/qwen-code/pull/19617)
**Author:** wenshao | **Status:** OPEN

Adds compact persisted full-index storage, parallel cross-process prefix verification for growing transcripts, and lightweight append-only turn/hook projections. Active conversations no longer rebuild or parse tens of megabytes synchronously.

### 6. [fix(core): Cumulative streaming delta normalization opt-in](https://github.com/QwenLM/qwen-code/pull/19589)
**Author:** four1er | **Status:** OPEN

Streaming text from OpenAI-compatible providers is no longer heuristically classified as cumulative snapshots. The `cumulativeStreamingDeltas` option defaults on only for DashScope-compatible providers, fixing the silent text drop bug.

### 7. [fix(web-shell): Abort SSE streams on clear/switch and release on pagehide](https://github.com/QwenLM/qwen-code/pull/19535)
**Author:** wenshao | **Status:** OPEN

Closes three SSE teardown gaps: clearing a navigation, switching conversations, and browser pagehide events now properly release event streams, preventing connection leaks until daemon stream limits are reached.

### 8. [chore(release): Stop shipping export renderer in npm tarball](https://github.com/QwenLM/qwen-code/pull/19568)
**Author:** yiliang114 | **Status:** OPEN

Removes redundant npm copies of the exported HTML transcript renderer script and stylesheet. Assets still upload to content-addressed Aliyun OSS URLs for CDN delivery; only the redundant tarball copies are removed.

### 9. [perf(cli): Avoid eager UI/DOM and temp-dir overhead in test setup](https://github.com/QwenLM/qwen-code/pull/19645)
**Author:** yiliang114 | **Status:** OPEN

Eliminates four per-file and per-test setup overheads in the CLI Vitest harness: syntax-highlighting grammar priming, DOM initialization, temp directory creation, and case-specific configurations—without weakening test isolation.

### 10. [fix(mcp): Exempt channel_loop from wildcard exclusion](https://github.com/QwenLM/qwen-code/pull/19510)
**Author:** whosedream | **Status:** OPEN

Wildcard entries in MCP exclusion lists (e.g., `*` or `channel_*`) no longer disable the built-in `channel_loop` server. Explicit exact exclusions for `channel_loop` remain effective, preserving internal MCP functionality.

---

## Feature Request Trends

### Provider Integration Expansion
- **Oracle Cloud Infrastructure (OCI) Generative AI** ([#16332](https://github.com/QwenLM/qwen-code/issues/16332)) — Community contributor proposing a Tier 1 provider preset for OCI, requesting maintainer buy-in before drafting implementation
- **Google/Gemini personal subscription login** ([#18890](https://github.com/QwenLM/qwen-code/issues/18890)) — P2 request to support direct OAuth/Gemini Code Assist sign-in without API key or Vertex AI setup

### Hook System Enhancements
- Conditional hook execution via `if` rules ([#19642](https://github.com/QwenLM/qwen-code/pull/19642)) — Implemented and under review
- Workspace-level extension installation in `.qwen/extensions` ([#18339](https://github.com/QwenLM/qwen-code/issues/18339)) — Align extensions with skills installation patterns

### Web Shell & UI Improvements
- Message transcript spacing and typography refinement ([#19657](https://github.com/QwenLM/qwen-code/pull/19657)) — Active PR for visual consistency
- Attention signals for GitHub/GitLab/Aone integration ([#19065](https://github.com/QwenLM/qwen-code/issues/19065)) — Follow-up work from PR #18887
- OpenTUI clipboard and right-click paste ([#16799](https://github.com/QwenLM/qwen-code/pull/16799)) — First-class mouse interactions for terminal UI

### CI/CD Optimization
- Tracking issue for 45-50 minute CI reduction ([#18998](https://github.com/QwenLM/qwen-code/issues/18998)) — Coordinated effort across test suite structure, build caching, and workflow triggers

---

## Developer Pain Points

### CI Pipeline Instability
Multiple issues with 100-250+ comments indicate that CI failures are severely impacting developer productivity. The Managed Agent gate and E2E test suites fail unpredictably, and the lack of test identification in some failures complicates debugging. The tracking issue for pipeline optimization ([#18998](https://github.com/QwenLM/qwen-code/issues/18998)) acknowledges the 45-50 minute wall time as a blocker.

### Session Management Surprises
- **Session restore rebuilds index from scratch** ([#19309](https://github.com/QwenLM/qwen-code/issues/19309), closed) — Repeatedly caused performance pain until fixed
- **Hosted Sessions fail on mass reopen** ([#19580](https://github.com/QwenLM/qwen-code/issues/19580)) — Race condition in suspend/resume handshake under concurrent load
- **Unattached sub-sessions leak background shells** ([#19252](https://github.com/QwenLM/qwen-code/issues/19252)) — Idle-reaper/active-work-hold deadlock

### MCP Configuration Friction
- **Approval gate bypass** ([#19414](https://github.com/QwenLM/qwen-code/issues/19414)) — Security-sensitive developers are concerned about subagent-defined MCP servers circumventing controls
- **Wildcard exclusion disables built-in servers** ([#19510](https://github.com/QwenLM/qwen-code/pull/19510)) — Fix in review, but pattern indicates confusing MCP configuration design
- **mcp add silently writes empty commands** ([#19273](https://github.com/QwenLM/qwen-code/issues/19273)) — CLI argument parsing fails silently for unknown flags

### Streaming and API Compatibility
The OpenAI-compatible streaming bug ([#19435](https://github.com/QwenLM/qwen-code/issues/19435)) dropping text silently has been reproduced by multiple developers. This undermines trust in the streaming pipeline and highlights gaps in provider compatibility testing.

### Sandbox and CLI Reliability
- **Exit 0 on startup failure** ([#19272](https://github.com/QwenLM/qwen-code/issues/19272)) — Scripts and CI jobs misinterpret failures as success
- **Arch Linux packaging conflicts** ([#18601](https://github.com/QwenLM/qwen-code/issues/18601)) — Node.js version pinning creates friction for Arch users

### Path Handling Edge Cases
- `session/cd` rejects legitimate `..`-prefixed directories ([#19588](https://github.com/QwenLM/qwen-code/issues/19588))
- Paginated read_file mixes headers with content ([#19494](https://github.com/QwenLM/qwen-code/issues/19494))

---

*End of digest. Data sourced from GitHub activity on 2026-12-09.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*