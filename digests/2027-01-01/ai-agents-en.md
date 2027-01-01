# OpenClaw Ecosystem Digest 2027-01-01

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2027-01-01 03:08 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

<think>The user wants me to generate a structured English OpenClaw project digest for 2027-01-01 based on the provided GitHub data. Let me analyze the data carefully and structure it according to the requested sections.

Let me extract key information:

**Today's Overview:**
- 500 issues updated in last 24h (297 open/active, 203 closed)
- 500 PRs updated in last 24h (339 open, 161 merged/closed)
- 3 new releases (v2026.12.25, v2026.11.36, v2026.12.24)

**Releases:**
- v2026.12.25: 189 commits, 170 PRs, 77 contributors
- v2026.11.36: gateway-only 'extended-stable' release (LTS equivalent)
- v2026.12.24: mentioned rollback improvements, knowledge page features

**Top Issues by comments:**
1. #130257 (23 comments) - Tasks ledger not recording tokens for delegated ACP runs
2. #130247 (22 comments) - Cron jobs cannot end, no --until/--max-runs
3. #160494 (20 comments) - Cron run rejected at session rotation
4. #161158 (19 comments) - Gateway restart reports failure but exits 0
5. #232621 (15 comments) - A2A task loses final answer
6. #165663 (12 comments) - Gateway-spawned workers not cleaned up
7. #155411 (10 comments) - Discord runtime inspection slow on Windows
8. #184798 (10 comments) - notifications.changed enqueues every update
9. #190485 (9 comments) - ask_user multi-question replies not bound
10. #205410 (9 comments) - Session slug lookup fails

**Top PRs:**
1. #236742 (XL, security, waiting on author) - Stop wrapping external content in warnings


2. #231132 (gateway, ready for maintainer) - Keep rewritten WebChat errors
3. #238151 (scripts, boat runners fix) - Mantis evidence test fix
4. #237579 (agents, image generation) - Ignore inherited model capability entries
5. #236300 (streaming, large) - Keep long streaming replies responsive
6. #237857 (memory-core) - Find memory words in split chunks
7. #238103 (backup keys for web search)
8. #235939 (exec security fix)
9. #237636 (CLI errors hide headers)
10. #227229 (message delivery) - Deliver parent answer after subagent yield

Looking at the recent activity, I'm seeing some critical patterns. The most pressing issues involve cron functionality—jobs can't terminate properly and there are admission problems during session rotation. There are also concerns around token tracking for delegated runs and gateway restart behavior that exits without properly signaling failure. On the positive side, several PRs are addressing streaming performance and memory handling, with some security improvements around header visibility in errors. The message delivery fix for parent answers after subagent yields is particularly notable for multi-agent workflows.
</think>


# OpenClaw Project Digest — 2027-01-01

## 1. Today's Overview

OpenClaw maintains high velocity with **500 issues and 500 PRs updated in the last 24 hours**. The project shows active development across gateway, CLI, and multiple platform targets (Android, iOS, web-ui). Three releases are current, including a gateway-only `extended-stable` LTS-equivalent release. Community engagement remains robust with critical issues around cron scheduling, session state management, and worker cleanup driving active discussion. The maintainer queue shows multiple PRs ready for review, indicating healthy pull request throughput.

---

## 2. Releases

### v2026.12.25
**189 commits · 170 pull requests · 77 contributors**

| Category | Details |
|----------|---------|
| Platform | General release |
| Link | [Release Notes](https://docs.openclaw.ai/releases/2026.12.25) |

### v2026.11.36
**Gateway-only `extended-stable` (LTS-equivalent) release**

- Includes OpenClaw from end of November 2026
- Contains critical security updates
- Reliability and performance fixes
- New model support features
- Recommended for production deployments requiring stability guarantees

### v2026.12.24
- Rollback improvements: failed upgrades preserve chats and restore `HEARTBEAT.md`
- Knowledge page owners can now compare and restore earlier versions
- Related issues: [#230670](https://github.com/openclaw/openclaw/issues/230670), [#214099](https://github.com/openclaw/openclaw/issues/214099)

---

## 3. Project Progress

### Notable PRs Merged/Closed Today

| PR | Author | Area | Summary |
|----|--------|------|---------|
| [#238130](https://github.com/openclaw/openclaw/pull/238130) | obviyus | scripts | Notify plugin authors that old SDK removal is postponed |
| [#238138](https://github.com/openclaw/openclaw/pull/238138) | daniel-lxs | knowledge | Fix Knowledge page save failure ("Citation does not describe the same retained source") |

### PRs Advancing (Open, High Activity)

| PR | Size | Author | Area | Summary | Status |
|----|------|--------|------|--------|--------|
| [#236742](https://github.com/openclaw/openclaw/pull/236742) | XL | daniel-lxs | docs | **Stop wrapping external content in model warnings** — eliminates `<<<EXTERNAL_UNTRUSTED>>>` markers for web pages, search results, PDFs, MCP results, and channel metadata | ⏳ waiting on author |
| [#236300](https://github.com/openclaw/openclaw/pull/236300) | XL | JasonBuildAI | streaming | **Keep long streaming replies responsive** — fixes quadratic streaming failure when text filters activate | ⏳ waiting on author |
| [#227229](https://github.com/openclaw/openclaw/pull/227229) | XL | KimGLee | acp | **Deliver parent answer after subagent yield** — fixes message delivery when bridge fails to send parent answer | ⏳ waiting on author |
| [#235939](https://github.com/openclaw/openclaw/pull/235939) | XL | joshavant | exec | **Keep approved wrappers in place when running commands** — macOS security fix for sandbox/lock acquisition | ⏳ waiting on author |
| [#231132](https://github.com/openclaw/openclaw/pull/231132) | S | Alix-007 | gateway | **Keep rewritten WebChat errors when agent run cannot start** | 👀 ready for maintainer look |

---

## 4. Community Hot Topics

### Most Active Issues (by Comment Count)

| Issue | Author | Comments | Priority | Summary | Link |
|-------|--------|----------|----------|---------|------|
| #130257 | geekforlife | 23 | P2 | **Tasks ledger records no tokens/cost for delegated ACP runs** — parent turn shows $0.04 vs child $14.14 unattributed | [Issue #130257](https://github.com/openclaw/openclaw/issues/130257) |
| #130247 | geekforlife | 22 | P3 | **Cron jobs cannot end: no --until/--max-runs flag** — scheduler has no end conditions | [Issue #130247](https://github.com/openclaw/openclaw/issues/130247) |
| #160494 | abacha | 20 | P2 | **Cron run rejected at admission on session rotation** — every retry re-enters same rejection | [Issue #160494](https://github.com/openclaw/openclaw/issues/160494) |
| #161158 | Angelojiang11 | 19 | P2 | **`gateway restart` reports failure but exits 0** — 60s readiness budget hardcoded, not configurable | [Issue #161158](https://github.com/openclaw/openclaw/issues/161158) |
| #232621 | kitiyeung | 15 | P1 | **A2A task loses final answer when agent waits for background command** — impact: message-loss | [Issue #232621](https://github.com/openclaw/openclaw/issues/232621) |

### Underlying Needs Analysis

1. **Delegated Run Accounting**: Users need accurate token/cost attribution across parent-child agent hierarchies (ACP architecture)
2. **Cron Lifecycle Control**: Enterprise users require bounded cron job execution with termination conditions
3. **Session Rotation Reliability**: Scheduled jobs must survive session ID changes gracefully
4. **Gateway Restart Transparency**: Operators need accurate exit codes and configurable health checks
5. **A2A Protocol Fidelity**: Multi-agent communication must preserve final answers through background command waits

---

## 5. Bugs & Stability

### Critical/High Severity (P1)

| Issue | Author | Severity | Impact | Summary | Fix PR |
|-------|--------|----------|--------|---------|--------|
| #232621 | kitiyeung | P1 | message-loss | **A2A task loses final answer with sessions_yield** | [#227229](https://github.com/openclaw/openclaw/pull/227229) |
| #162636 | lolaopenclaw | P1 | crash-loop | **Gateway shutdown hits 325s deadline** — spawn-broker worker never exits | — |

### P2 Issues with Active Fix PRs

| Issue | Fix PR | Summary |
|-------|--------|---------|
| [#161158](https://github.com/openclaw/openclaw/issues/161158) | — | `gateway restart` failure exit code |
| [#232509](https://github.com/openclaw/openclaw/issues/232509) | — | Claude Code runtime hides answers as "thinking" |
| [#213066](https://github.com/openclaw/openclaw/issues/213066) | — | Nested Gateway disables parent's LaunchAgent |

### Regression Watch

- **Worker Cleanup**: [#165663](https://github.com/openclaw/openclaw/issues/165663) — Gateway-spawned workers not cleaned up → high CPU/RSS, SQLite lock contention
- **Discord Runtime**: [#155411](https://github.com/openclaw/openclaw/issues/155411) — Tens of seconds delay on Windows before JSON output

---

## 6. Feature Requests & Roadmap Signals

### Notable Feature Requests

| Issue | Author | Priority | Summary | Likelihood |
|-------|--------|----------|---------|------------|
| [#183094](https://github.com/openclaw/openclaw/issues/183094) | etzelm | P2 | **Faster `backup create --verify`** — 25 min for 16 GB archive, Gateway down for all of it | High |
| [#197878](https://github.com/openclaw/openclaw/issues/197878) | fatherkam | P3 | **Guarded prev/next session shortcuts** (Cmd+[/]/Ctrl+[/]) in Control UI | Medium |
| [#209649](https://github.com/openclaw/openclaw/issues/209649) | — | — | **Model provider discovery** in single dialog (blocked by [#223940](https://github.com/openclaw/openclaw/pull/223940)) | High |

### Roadmap Indicators

PR activity suggests upcoming focus areas:
- **Android UX improvements**: Multiple PRs (#237681, #237682, #237680, #237678, #237596) indicate major Android UI refresh
- **Streaming reliability**: Large-scale fix for quadratic streaming (#236300)
- **External content handling**: Removing untrusted wrappers to improve model context (#236742)
- **Plugin SDK stability**: Postponed SDK removal indicates careful migration planning

---

## 7. User Feedback Summary

### Persistent Pain Points

| Category | Example | Issue |
|----------|---------|-------|
| **Cost Attribution** | "Parent turn $0.04 vs child $14.14" — delegated runs untrackable | [#130257](https://github.com/openclaw/openclaw/issues/130257) |
| **Cron Limitations** | "No until / max-runs / expire flag" — cannot bound scheduled jobs | [#130247](https://github.com/openclaw/openclaw/issues/130247) |
| **Memory Growth** | "79,127 active transcript events over 17 days" — per-turn hydration slows | [#209573](https://github.com/openclaw/openclaw/issues/209573) |
| **Backup Duration** | "23 to 25 minutes for 16 GB archive, Gateway down for all of it" | [#183094](https://github.com/openclaw/openclaw/issues/183094) |

### Positive Feedback Signals

- Rollback improvements in v2026.12.24 received community thanks: [@RomneyDa](https://github.com/RomneyDa), [@daniel-lxs](https://github.com/daniel-lxs), [@BObereder](https://github.com/BObereder), [@obviyus](https://github.com/obviyus)
- Knowledge page version comparison praised by users managing documentation

---

## 8. Backlog Watch

### Long-Unanswered Issues Requiring Maintainer Attention

| Issue | Age | Comments | Status | Summary |
|-------|-----|----------|--------|---------|
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | ~5 months | 23 | open | Tasks ledger token tracking for ACP |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) | ~5 months | 22 | open | Cron job end conditions |
| [#160494](https://github.com/openclaw/openclaw/issues/160494) | ~4 months | 20 | open | Session rotation cron rejection |
| [#161158](https://github.com/openclaw/openclaw/issues/161158) | ~4 months | 19 | closed | Gateway restart exit code |
| [#165663](https://github.com/openclaw/openclaw/issues/165663) | ~3 months | 12 | closed | Worker cleanup |

### PRs Ready for Review

| PR | Author | Size | Area | Summary |
|----|--------|------|------|---------|
| [#231132](https://github.com/openclaw/openclaw/pull/231132) | Alix-007 | S | gateway | WebChat error preservation |
| [#238139](https://github.com/openclaw/openclaw/pull/238139) | vincentkoc | M | web-ui | Node-only path helpers in Chat |
| [#238151](https://github.com/openclaw/openclaw/pull/238151) | vyctorbrzezowski | XS | scripts | Mantis test on Boat runners |
| [#238149](https://github.com/openclaw/openclaw/pull/238149) | roboclaw-bot | S | agents | Plugin metadata caching |
| [#192877](https://github.com/openclaw/openclaw/pull/192877) | 651juan | S | agents | Utility-model helper 401 fix |

---

*Digest generated from OpenClaw repository activity on 2027-01-01. Data sourced from GitHub API via OpenClaw issue/PR metadata.*

---

## Cross-Ecosystem Comparison

<think>The user wants me to generate a cross-project comparison report based on the five project digests I created. Let me analyze the data from each project and create a comprehensive, professional report.

Let me compile the key data points:

**OpenClaw:**
- 500 issues, 500 PRs (24h)
- 3 releases (including LTS)
- Active security work
- Strong cron/multi-agent focus
- Large community (77 contributors on last release)

**Hermes Agent:**
- 50 issues, 50 PRs (24h)
- 1 canary release (v1.1.2+canary)
- Kanban/worker reliability focus
- Feishu plugin maturity
- MCP conformance work

**IronClaw:**
- No activity (0 issues, 0 PRs)
- Possibly inactive or archived

**QwenPaw:**
- 12 issues, 19 PRs (24h)
- No releases today
- Windows compatibility focus
- Provider ecosystem expansion
- Session performance optimization

**ZeroClaw:**
- 50 issues, 50 PRs (24h)
- v0.9.2 release pending
- Security-first approach (shell allowlist, OTP)
- Goal Mode V1 (17 slices, ~3 months in draft)
- RUSTSEC advisories pending

Let me structure this into a professional comparison report.
</think>


# Personal AI Assistant & Agent Open-Source Ecosystem Report

**Report Date:** January 1, 2027  
**Scope:** OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant and agent open-source ecosystem in early 2027 shows a maturing but highly differentiated landscape. Four of the five tracked projects demonstrate active development, with **OpenClaw** leading in raw velocity (500 issues/PRs per 24 hours), while **Hermes Agent** and **ZeroClaw** maintain substantial but more measured activity. The ecosystem is converging on several architectural patterns—multi-agent task orchestration, session state durability, and context-window optimization—while diverging sharply on platform targets, security models, and enterprise readiness. A notable gap exists: **IronClaw** shows zero activity, suggesting either archival or minimal community engagement, which warrants monitoring for ecosystem consolidation.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Releases (24h) | Health Indicator | Velocity Tier |
|---------|-------------|-----------|----------------|-----------------|---------------|
| **OpenClaw** | 500 | 500 | 3 (incl. LTS) | 🔥 High | Tier 1 — Massively Active |
| **Hermes Agent** | 50 | 50 | 1 (canary) | ✅ Healthy | Tier 2 — Active |
| **IronClaw** | 0 | 0 | 0 | ⚠️ Inactive | Tier 4 — Dormant |
| **QwenPaw** | 12 | 19 | 0 | ✅ Healthy | Tier 3 — Moderate |
| **ZeroClaw** | 50 | 50 | 0 (release pending) | ⚠️ Mixed | Tier 2 — Active (security debt) |

**Key Observations:**

- **OpenClaw** operates at 10× the velocity of peers, with an order-of-magnitude larger contributor base (77 on last release vs. typical 3–8 per PR)
- **QwenPaw** has the best PR-to-issue ratio (19 PRs vs. 12 issues), indicating feature-driven development over bug-fix churn
- **ZeroClaw** shows security debt (RUSTSEC advisories) alongside strong feature work, a risk flag for enterprise adoption
- **IronClaw** is effectively inactive and should be monitored for potential deprecation or community handoff

---

## 3. OpenClaw's Position

### Advantages vs. Peers

| Dimension | OpenClaw | Peer Comparison |
|-----------|----------|-----------------|
| **Throughput** | 500 issues/PRs per day | 10× Hermes/ZeroClaw; 40× QwenPaw |
| **Release Cadence** | 3 releases in 24h, including LTS | Only Hermes matches with canary builds |
| **LTS/Stability** | `extended-stable` gateway-only release | ZeroClaw (v0.9.x), Hermes (canary only) — no formal LTS |
| **Scope** | Full platform parity (Android, iOS, web-ui, gateway, CLI) | QwenPaw focuses on AgentScope Platform; ZeroClaw on self-hosted |
| **Community Size** | 77 contributors per release cycle | Typically 3–8 per major PR across peers |

### Technical Approach Differences

- **OpenClaw** prioritizes **horizontal platform coverage** (four UI targets + gateway + CLI), treating mobile and desktop as first-class citizens
- **Hermes Agent** invests in **platform-specific depth** (Feishu plugin ecosystem, Kanban multi-agent workflows)
- **ZeroClaw** takes a **security-hardened self-hosted** approach with formal approval policies and audit trails
- **QwenPaw** focuses on **provider abstraction** (built-in providers, model discovery APIs)

### Community Size Comparison

OpenClaw's 77-contributor release cycle far exceeds peer norms, suggesting either a larger paid/maintainer team, stronger open-source appeal, or broader contributor onboarding. This scale enables the project's horizontal platform strategy while maintaining release velocity.

---

## 4. Shared Technical Focus Areas

Cross-project analysis reveals converging requirements that represent the ecosystem's collective technical challenges:

### A. Session State & Context Management

| Project | Specific Need |
|---------|---------------|
| **OpenClaw** | Session slug lookup failures, session rotation breaking cron jobs, parent/child token attribution across ACP hierarchies |
| **Hermes Agent** | Memory providers missing `cwd` in Gateway sessions, Kanban worker crashes at context compression |
| **QwenPaw** | 5–13s session switch latency on NFS-backed workspaces, batch history fork optimization |
| **ZeroClaw** | System prompt budget not enforced, skills silently dropped, session transcript concurrent-writer data loss |

**Cross-cutting requirement:** Durable, fast, and semantically consistent session state across distributed/multi-process architectures. Every project is grappling with context boundary management.

### B. Multi-Agent Orchestration & Worker Reliability

| Project | Specific Need |
|---------|---------------|
| **OpenClaw** | Tasks ledger tracking across delegated ACP runs, gateway-spawned worker cleanup |
| **Hermes Agent** | Kanban workers hard-fail at finalize on long runs, compression race conditions |
| **QwenPaw** | Plan mode + subagent slow performance (122-min tasks with 30 workers) |
| **ZeroClaw** | ACP turn persistence on daemon RPC path, cron recursion guards |

**Cross-cutting requirement:** Production-grade multi-agent task execution with bounded resource usage, retry safety, and failure isolation.

### C. Context Window & Token Efficiency

| Project | Specific Need |
|---------|---------------|
| **OpenClaw** | Quadratic streaming failure when text filters activate, long streaming responsiveness |
| **Hermes Agent** | Skill index injection costs ~800 tokens per call; semantic retrieval requested |
| **QwenPaw** | Reduce `run_tool_batch` prompt overhead via on-demand schema loading |
| **ZeroClaw** | System prompt budget defaults to unlimited (silent skill drops), history pruning config is inert |

**Cross-cutting requirement:** Proactive context window management with user-visible budget controls and graceful degradation strategies.

### D. Platform-Specific Stability

| Project | Specific Need |
|---------|---------------|
| **OpenClaw** | Discord runtime inspection slow on Windows, gateway restart exit codes |
| **Hermes Agent** | Windows zombie Kanban processes, macOS iTerm2 Shift+Enter newline |
| **QwenPaw** | Mixed UTF-8/CP936 encoding on Windows, AppContainer ACE breaks unrelated apps |
| **ZeroClaw** | Windows Qdrant test failures, shell allowlist bypass via equivalent command forms |

**Cross-cutting requirement:** Cross-platform parity, particularly Windows, where encoding, sandboxing, and process management challenges are concentrated.

---

## 5. Differentiation Analysis

| Project | Primary Focus | Target User | Architecture Philosophy |
|---------|--------------|-------------|------------------------|
| **OpenClaw** | Horizontal platform parity, ACP multi-agent protocol, knowledge/collaboration features | Mass-market consumers + developers; mobile-first | Full-stack monorepo with 4 UI targets |
| **Hermes Agent** | Kanban task orchestration, Feishu/enterprise integration, MCP conformance | Teams, enterprises on Lark/Feishu | Plugin-centric with kanban-specific abstractions |
| **QwenPaw** | Provider abstraction, AgentScope Platform deployment, voice chat | Developers + hosted platform operators | Provider-driven with platform-as-deployment target |
| **ZeroClaw** | Security hardening, approval policies, self-hosted deployment | Security-conscious self-hosters, enterprises | Security-first with formal policy enforcement |
| **IronClaw** | Unknown (inactive) | — | — |

**Strategic Positioning:**
- **OpenClaw** competes on breadth and consumer accessibility
- **Hermes Agent** and **ZeroClaw** target enterprise/organizational workflows with complementary angles (collaboration vs. security)
- **QwenPaw** occupies the developer-platform niche with provider flexibility
- The four active projects collectively cover the full spectrum from consumer to enterprise self-hosted, suggesting a healthy ecosystem rather than direct head-to-head competition

---

## 6. Community Momentum & Maturity

### Activity Tiers

| Tier | Project | Characteristics |
|------|---------|----------------|
| **1 — Rapid Iteration** | **OpenClaw** | 500 issues/PRs per day; 3 simultaneous releases; massive contributor base; chasing feature breadth and platform parity |
| **2 — Active Development** | **Hermes Agent**, **ZeroClaw** | 50 issues/PRs per day; significant PR queues; advancing major features (Kanban V1, Goal Mode V1); security debt present in ZeroClaw |
| **3 — Moderate Activity** | **QwenPaw** | 12–19 items per day; quality-focused PR work; Windows compatibility and provider expansion |
| **4 — Dormant** | **IronClaw** | Zero activity; likely archived or unmaintained |

### Stabilization Signals

- **Hermes Agent** is approaching feature stability: Feishu plugin is mature (multiple PRs merged), Kanban reliability work is in final stages, MCP conformance is being added to CI
- **ZeroClaw** is mid-architecture: Goal Mode V1 is 12/17 slices complete after ~3 months; security features suggest pre-production hardening
- **OpenClaw** shows no stabilization signals; velocity suggests continued rapid evolution

### Risk Indicators

- **ZeroClaw**: RUSTSEC advisories (2026-0691 through 0704) unaddressed — enterprise users should delay production adoption
- **IronClaw**: Complete inactivity is a warning sign for dependency security and community abandonment
- **QwenPaw**: Platform deployment breakage (Issue #9596) affecting users of AgentScope Platform indicates deployment pipeline risk

---

## 7. Trend Signals

The following patterns emerge from cross-project community feedback, representing actionable intelligence for AI agent developers:

### A. Demand for Privacy-Preserving Search

**Signal:** 8 comments on ZeroClaw's SearXNG request; DuckDuckGo CAPTCHA handling failures across multiple projects  
**Implication:** Autonomous agent deployments need self-hosted search alternatives. Operators不愿意 rely on third-party search APIs that introduce rate limits or CAPTCHA blocks. **Opportunity:** Integrate SearXNG, Searxng, or private search backends as first-class providers.

### B. Enterprise Multi-Agent Workflows Are Production-Critical

**Signal:** Kanban reliability (Hermes), ACP delegation accounting (OpenClaw), cron recursion guards (ZeroClaw), subagent orchestration performance (QwenPaw)  
**Implication:** Multi-agent task orchestration has moved from experimental to operational. Users are running 30-worker Kanban boards and delegating sub-tasks to specialists. Infrastructure must support bounded execution, failure isolation, and cost attribution across agent hierarchies. **Opportunity:** Standardized multi-agent protocols with built-in telemetry, timeout management, and delegation transparency.

### C. Context Management Is the Primary Stability Bottleneck

**Signal:** 7+ distinct context/compression/session issues across all four active projects  
**Implication:** Context window management—not model capability—is the limiting factor for production deployments. Silent failures (ZeroClaw's skill drops, Hermes's memory CWD gaps) erode trust. **Opportunity:** Standardized context budget APIs with observable thresholds, graceful degradation, and user-configurable policies.

### D. Windows Is an Under-Served Platform

**Signal:** Encoding bugs (QwenPaw), sandbox ACE inheritance breaking unrelated apps (QwenPaw), zombie processes (Hermes), Qdrant test failures (ZeroClaw), iTerm2 issues (Hermes), gateway restart exit codes (OpenClaw)  
**Implication:** Windows represents a significant and underserved user base. Cross-platform abstractions are leaking at the OS/sandbox/process level. **Opportunity:** Invest in Windows-first CI, dedicated Windows sandbox testing, and platform parity documentation.

### E. Configuration Systems Need Audit and Simplification

**Signal:** ZeroClaw has inert config keys; OpenClaw has "needs-decision" issues on config rigidity; users confused by settings that do nothing  
**Implication:** Config systems have accumulated dead code that erodes operator trust. **Opportunity:** Conduct config audits, mark deprecated keys as errors, and provide migration guides for breaking changes.

### F. Provider Ecosystem Expansion Is a Competitive Moat

**Signal:** QwenPaw adding AI API and Voight providers; Hermes adding MCP conformance; OpenClaw's provider discovery feature  
**Implication:** Model provider abstraction is a key differentiator. Projects with broader provider support attract more users with diverse API access. **Opportunity:** Invest in provider discovery APIs, standardized provider metadata schemas, and automatic fallback chains.

---

## Recommendations for Technical Decision-Makers

| Audience | Recommendation |
|----------|----------------|
| **Enterprise adopters** | Wait for ZeroClaw to address RUSTSEC advisories before production deployment; consider Hermes Agent for Feishu-integrated workflows |
| **Consumer product teams** | OpenClaw's platform parity and release cadence make it the strongest candidate for multi-surface deployments |
| **Self-hosted operators** | ZeroClaw offers the most security-hardened architecture but requires monitoring for advisory resolution |
| **AI agent developers** | Cross-project convergence on context management, multi-agent orchestration, and Windows stability suggests these are solved problems in one project that others have not yet addressed—benchmark against OpenClaw's ACP protocol and Hermes Agent's Kanban patterns |
| **Plugin/extension authors** | Hermes Agent's Feishu ecosystem and QwenPaw's provider model represent the most active extension surfaces |

---

*Report compiled from community digest data across five projects on 2027-01-01. Activity metrics reflect 24-hour trailing windows from GitHub API data.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to generate a structured project digest for Hermes Agent based on the provided GitHub data. Let me analyze the data and create a comprehensive digest following the requested sections.

Let me break down the data:

1. **Issues**: 50 total, 46 open, 4 closed
2. **PRs**: 50 total, 39 open, 11 merged/closed
3. **New Release**: v1.1.2+canary.20261231T064742Z (December 31, 2026)

**Key Issues to highlight:**
- #35121: Memory quota exceeded as non-retryable failure (9 comments - highest)
- #179190: Kanban workers hard-fail at finalize on long runs (7 comments)
- #35057: macOS iTerm2 Shift+Enter issue (5 comments, closed with fix)
- #144869: Memory providers get no cwd in gateway/Desktop sessions (5 comments)
- #162556: read_file EACCES reported as transient (4 comments)

**Key PRs:**
- #181158: fix(compaction): exempt kanban workers from prepare-ahead compaction
- #181149: fix(redact): mask token split from auth scheme string (security fix)
- #181262: fix(stt): run TinyASR on unmigrated configs
- #181240: fix(desktop): flag fallback models and pick up live catalogs
- Several Feishu plugin improvements
- Various tool fixes

Let me structure this into the digest format requested.
</think>


# Hermes Agent Project Digest

**Date:** January 1, 2027  
**Repository:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

The Hermes Agent project demonstrates high development velocity on this New Year's Day, with 50 issues and 50 PRs updated in the last 24 hours. The project has just released v1.1.2-canary (December 31, 2026), marking continued progress on the 1.1.x release track. Active development focuses on stability improvements for Kanban workers, memory management refinements, and cross-platform desktop fixes. The community shows particular interest in gateway configuration flexibility, MCP server integration, and Feishu platform enhancements. Overall project health appears strong with active bug triaging and feature development across agent, CLI, and desktop components.

---

## 2. Releases

### v1.1.2+canary.20261231T064742Z

**Release Date:** December 31, 2026  
**Type:** Canary Release

The latest canary build includes Hermes Desktop downloads for macOS Apple Silicon (DMG). No explicit changelog details provided in release notes, but the timing suggests stabilization work toward the 1.1.2 stable release.

**Downloads:**
| Platform | Architecture | Artifact |
|----------|--------------|----------|
| macOS | Apple Silicon (M-series) | [DMG](https://hermes-assets.nousresearch.com/) |

---

## 3. Project Progress

### Merged/Closed PRs Today

| PR | Author | Summary | Area |
|----|--------|---------|------|
| [#107794](https://github.com/NousResearch/hermes-agent/pull/107794) | qaz8545355 | Feishu card body polish + elapsed/model footer (opt-in auto cards) | Feishu Plugin |
| [#172621](https://github.com/NousResearch/hermes-agent/pull/172621) | teknium1 | Nous plan exhausted helpers now respect chat's backup setting | Billing/Aux |
| [#97865](https://github.com/NousResearch/hermes-agent/pull/97865) | Xiaochengzi2048 | Feishu interactive card reply mode with streaming via PATCH API | Feishu Plugin |
| [#141162](https://github.com/NousResearch/hermes-agent/pull/141162) | bigbearcool | Opt-in native conversation cards and interactive prompts | Feishu Plugin |
| [#141129](https://github.com/NousResearch/hermes-agent/issues/141129) | unimax-io | (Closed) Feishu card handlers can now access form submission data | Feishu Plugin |
| [#35057](https://github.com/NousResearch/hermes-agent/issues/35057) | maxonliu | (Closed) macOS iTerm2 Shift+Enter inserts newline in prompt_toolkit CLI | CLI |
| [#82926](https://github.com/NousResearch/hermes-agent/issues/82926) | Audrey-cn | (Closed) Feishu quoting CardKit v2 cards now accessible | Feishu Plugin |
| [#122649](https://github.com/NousResearch/hermes-agent/issues/122649) | ThreeBigBoy | (Closed) Feishu approval card button click responding | Feishu Plugin |

**Key Advancements:**
- **Feishu Platform Maturity:** Multiple PRs merged for Feishu/Lark integration, including interactive cards, form handling, and streaming support
- **Billing Reliability:** Fix ensures helper calls on exhausted Nous plans follow the same fallback settings as the main chat
- **CLI Usability:** iTerm2 multi-line input now works as expected

---

## 4. Community Hot Topics

### Most Active Issues (by comment count)

| Issue | Author | Comments | Topic |
|-------|--------|----------|-------|
| [#35121](https://github.com/NousResearch/hermes-agent/issues/35121) | EndeavorYen | 9 | Memory quota exceeded treated as retryable; needs fix to be non-retryable |
| [#179190](https://github.com/NousResearch/hermes-agent/issues/179190) | rdna3-forge | 7 | Kanban workers crash at finalize on long runs (compression race) |
| [#35057](https://github.com/NousResearch/hermes-agent/issues/35057) | maxonliu | 5 | macOS iTerm2 Shift+Enter submits instead of newline (🔒 Fixed) |
| [#144869](https://github.com/NousResearch/hermes-agent/issues/144869) | leobrizolladev | 5 | Memory providers missing `cwd` in Gateway/Desktop sessions |
| [#162556](https://github.com/NousResearch/hermes-agent/issues/162556) | RecursiveRabbit | 4 | read_file reports EACCES as transient sandbox failure |

### Most Active PRs (by community engagement)

| PR | Author | Summary | Focus Area |
|----|--------|---------|------------|
| [#181149](https://github.com/NousResearch/hermes-agent/pull/181149) | Fourfire-lee | Token redaction fix for split auth scheme strings | 🔒 Security |
| [#181158](https://github.com/NousResearch/hermes-agent/pull/181158) | rdna3-forge | Exempt Kanban workers from prepare-ahead compaction | Stability |
| [#154765](https://github.com/NousResearch/hermes-agent/pull/154765) | teknium1 | Terminal commands can keep running on timeout (opt-in) | CLI Flexibility |
| [#131078](https://github.com/NousResearch/hermes-agent/pull/131078) | teknium1 | MCP sign-in fixes; Basic-only client secrets now work | MCP Integration |
| [#161286](https://github.com/NousResearch/hermes-agent/pull/161286) | iamhenry | Load plugins before streaming STT lookup | TTS/Voice |

### Underlying Community Needs Analysis

**1. Kanban Reliability:** Multiple issues (#179190, #181158) highlight that long-running Kanban worker sessions crash during context compression. The community needs production-stable multi-agent task execution.

**2. Memory Management:** Issues #35121 and #144869 indicate the memory system has gaps in quota handling and working directory propagation, affecting agent consistency across interfaces.

**3. MCP Integration Maturity:** PR #131078 addresses MCP conformance suite compatibility, signaling that MCP server integration is a priority use case for power users.

**4. Cross-Platform Desktop Parity:** Issues affecting Windows Arabic UI (#178877), macOS Desktop approvals (#178501), and model picker truncation (#35115) indicate desktop client needs platform-specific attention.

---

## 5. Bugs & Stability

### Critical/High Priority Bugs

| Issue | Severity | Status | Summary | Fix PR |
|-------|----------|--------|---------|--------|
| [#179190](https://github.com/NousResearch/hermes-agent/issues/179190) | **P2** | Open | Kanban workers hard-fail at finalize on long runs (exit 1, crash-loop) | [#181158](https://github.com/NousResearch/hermes-agent/pull/181158) filed |
| [#162556](https://github.com/NousResearch/hermes-agent/issues/162556) | **P2** | Open | read_file reports EACCES as transient failure with fabricated file_size: 0 | None yet |
| [#167260](https://github.com/NousResearch/hermes-agent/issues/167260) | **P2** | Open | ACP gateway mode: editor MCP servers reconnect between session/new and first prompt | None yet |
| [#178178](https://github.com/NousResearch/hermes-agent/issues/178178) | **P2** | Open | Desktop fails to start with gateway v2026.8.19 or older ("Gateway starting (deadline)") | None yet |
| [#61923](https://github.com/NousResearch/hermes-agent/issues/61923) | **P3** | Open | Windows: Kanban worker zombie processes persist after task completion | None yet |

### Security Issues

| Issue/PR | Type | Summary |
|----------|------|---------|
| [#181149](https://github.com/NousResearch/hermes-agent/pull/181149) | 🔒 Fix | Token split from auth scheme string not masked in logging |

### Stability Concerns

- **Context Compression Race:** Issue #179190 describes a crash-loop where Kanban workers die at finalize with `owner admission settled failed` after crossing the context-compression threshold. PR #181158 aims to exempt Kanban workers from prepare-ahead compaction.

- **Gateway Config Freezes:** Issue #159567 reports that changing sandbox settings requires a full gateway restart, affecting all live chats. Classified as "needs-decision" with large effort estimate.

- **Memory Provider CWD Gap:** Issue #144869 shows memory providers receive no working directory in Gateway/Desktop sessions, while TUI sessions work correctly—a consistency regression.

---

## 6. Feature Requests & Roadmap Signals

### High-Value Feature Requests

| Issue | Author | Comments | Request | Roadmap Signal |
|-------|--------|----------|---------|---------------|
| [#34977](https://github.com/NousResearch/hermes-agent/issues/34977) | roylo | 3 | Per-board `kanban.orchestrator_profile` override | Multi-tenant Kanban |
| [#34782](https://github.com/NousResearch/hermes-agent/issues/34782) | alain-san | 2 | Global self-improving skills need first-class home | Skills Architecture |
| [#34823](https://github.com/NousResearch/hermes-agent/issues/34823) | derniesner | 2 | Semantic/per-message skill retrieval (currently only matches first message) | Skills Efficiency |
| [#34745](https://github.com/NousResearch/hermes-agent/issues/34745) | johntika | 2 | Paginated memory with keyword search (Memory Pages) | Memory System |
| [#154765](https://github.com/NousResearch/hermes-agent/pull/154765) | teknium1 | — | Terminal commands persist on timeout (opt-in `background_on_timeout`) | CLI Resilience |

### Predicted Next Version Priorities

Based on issue clustering and PR activity:

1. **Kanban Stability Fixes** — The compaction race (#179190/#181158) appears near resolution and likely targets 1.1.2 stable
2. **Feishu Platform Polish** — Multiple merged PRs indicate ongoing Feishu investment
3. **MCP Conformance** — PR #131078 bringing official MCP conformance suite to CI signals improved MCP ecosystem support
4. **Desktop Multi-Platform Fixes** — Model picker layout, approval flows, and Arabic UI issues suggest desktop client focus

---

## 7. User Feedback Summary

### Pain Points

| Category | Issue | User Report |
|----------|-------|-------------|
| **Memory Loss** | #35121 | Repeated memory tool failures when quota exceeded; same turn produces repeated exact failure warnings |
| **Kanban Crashes** | #179190 | Long-running worker sessions die at finalize, causing crash-loops that burn retry budget |
| **Config Rigidity** | #159567 | Every sandbox setting change requires full gateway restart, killing all live chats |
| **MCP Reconnections** | #167260 | Editor MCP servers reconnect between session creation and first prompt, breaking single-claim tokens |
| **Vision Cache Collision** | #62574 | LMCache KV cache collision causes hallucination when question text is identical across different images |

### Positive Feedback Indicators

- **iTerm2 Fix (🔒):** Issue #35057 closed—community appreciates Shift+Enter newline fix (5 comments, 3 👍)
- **Feishu Improvements:** Multiple PRs merged for card polish, form handling, and streaming indicate strong platform investment appreciated
- **Billing Fix:** PR #172621 ensures helper calls respect user's backup settings, preventing unexpected cost shifts

### Use Cases Surfacing

- **Multi-board Kanban:** Users want per-board orchestrator profiles for different projects on single install
- **Semantic Skill Retrieval:** Current full skill index injection costs ~800 tokens per call; semantic matching requested
- **Background Terminal Jobs:** Users want long-running commands (builds, tests) to survive timeout instead of being killed

---

## 8. Backlog Watch

### Long-Unanswered Important Issues

| Issue | Age | Comments | Priority | Concern |
|-------|-----|----------|----------|---------|
| [#62574](https://github.com/NousResearch/hermes-agent/issues/62574) | ~6 months | 1 | P3 | LMCache KV collision causing vision hallucination—needs investigation |
| [#61923](https://github.com/NousResearch/hermes-agent/issues/61923) | ~6 months | 1 | P3 | Windows zombie processes in Kanban workers—architectural gaps |
| [#54780](https://github.com/NousResearch/hermes-agent/issues/54780) | ~6 months | 1 | P3 | Billing client reads response bodies without cap—potential DoS vector |
| [#34823](https://github.com/NousResearch/hermes-agent/issues/34823) | ~7 months | 2 | P3 | Semantic skill retrieval only matches first message—inefficient for long sessions |
| [#34782](https://github.com/NousResearch/hermes-agent/issues/34782) | ~7 months | 2 | P3 | Global self-improving skills have no first-class home—architecture gap |

### PRs Awaiting Review/Merge

| PR | Age | Summary | Blockers |
|----|-----|---------|----------|
| [#131078](https://github.com/NousResearch/hermes-agent/pull/131078) | ~3 months | MCP sign-in fixes + conformance suite CI | ci-reviewed tag set |
| [#154765](https://github.com/NousResearch/hermes-agent/pull/154765) | ~1.5 months | Terminal background_on_timeout opt-in | Needs maintainer decision |
| [#165619](https://github.com/NousResearch/hermes-agent/pull/165619) | ~1 month | claude-code skill permissions/hooks/MCP fixes | Active development |

### Maintainer Attention Needed

1. **Issue #159567** (Gateway config freezes) — Tagged `needs-decision`, `effort-large`, affects all users modifying sandbox settings
2. **Issue #162241** (nous_cloud env text error) — Documents incorrect `/opt/data` persistence claim; affects hosted users
3. **Issue #165607** (Context-length auto-detection fails behind llama-swap) — Causes 256K fallback instead of proper detection

---

**Digest Generated:** 2027-01-01  
**Data Source:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) GitHub API (last 24h)

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to generate a structured English QwenPaw project digest for 2027-01-01 based on the provided GitHub data. Let me analyze the data carefully:

**Data Overview:**
- Issues updated in last 24h: 12 (open/active: 12, closed: 0)
- PRs updated in last 24h: 19 (open: 18, merged/closed: 1)
- New releases: 0

**Latest Issues (12 items):**
1. #9596 - Bug: QwenPaw Console on AgentScope Platform fails to start (ChunkLoadError, 404)
2. #9586 - Bug: execute_shell_command mis-decodes mixed UTF-8/CP936 output on Windows
3. #9587 - Question: Suggest unified WebP screenshots at 85% quality
4. #9579 - Bug: Read-only mount ACE on user home directory breaks unrelated Chromium/Electron apps
5. #9580 - Question: Plan mode + subagent running slow
6. #9143 - Proposal: Generic remote tool execution capability for QwenPaw Runtime
7. #9130 - Proposal: Migrate shared space capability to Hub team Runtime
8. #9592 - Bug: run_tool_batch(last_only=True) returns intermediate text after attachment
9. #9590 - Feature: Keep deleting files for 15 days after session deletion
10. #9584 - Feature: Load tool schemas on demand and offer minimal context for delegated tasks
11. #9582 - Performance: Session switch takes 5-13s on network-backed workspaces
12. #9578 - Feature: Reduce run_tool_batch prompt overhead by loading extended examples on demand

**Latest Pull Requests (19 items):**
1. #9595 - fix(providers): keep shared Anthropic clients open until in-flight requests drain
2. #9588 - feat(providers): add AI API (aiapi.network) as a built-in provider


3. #8480 - fix(channels): keep control-command routing on user's own text in quoted replies
4. #8626 - feat(crons): per-job thinking_level override
5. #9594 - fix(shell): decode mixed-encoding output and strip ANSI escape sequences
6. #9593 - fix(tools): omit intermediate text after attachments in compact batches
7. #9591 - fix(sandbox): prevent inheritable AppContainer grants on sensitive Windows roots
8. #9474 - feat(plugins): add shape, depth and focus theme tokens
9. #9589 - feat(providers): add Voight as a built-in provider
10. #9436 - feat(skills): sort skills by name or last updated
11. #9585 - feat(runtime): route subscriptions and delegated work through session messaging (WIP)
12. #9558 - refactor(channels): decouple worker startup from platform connectivity
13. #9417 - feat(console): add full-duplex voice chat with agent handoffs
14. #9583 - perf(chats): batch history fork capability lookups
15. #9011 - fix(console): keep Android keyboard Enter in the chat draft
16. #9581 - feat(loop): persist mode selection per session and unify active mode switching
17. #9577 - fix(agents): isolate workflow fork scopes by parent session
18. #9529 - fix(models): surface stale session model errors and recovery guidance
19. #8020 - feat(providers): add cooldown to model fallback candidates

The merged PR #9436 is currently under review. Activity across the project shows solid engagement with 12 issues and 19 pull requests, though no new releases have shipped yet. Windows compatibility continues to be a focus area with multiple PRs addressing encoding problems, sandbox isolation, and platform connectivity. The provider ecosystem is expanding through new integrations, while performance improvements in chat handling and caching are actively being developed.
</think>


# QwenPaw Project Digest — 2027-01-01

---

## 1. Today's Overview

QwenPaw enters the new year with **high development velocity**: 12 issues and 19 pull requests were updated in the last 24 hours, indicating active maintenance and feature work. No new releases were published today, but a significant number of PRs are advancing through the pipeline—including fixes targeting Windows encoding bugs, performance optimizations for network-backed workspaces, and new provider integrations. The project demonstrates healthy community engagement with first-time contributors submitting both bug fixes and feature additions.

---

## 2. Releases

**No new releases** were published in the last 24 hours.

---

## 3. Project Progress

### Merged/Closed PRs
| PR | Title | Size | Status |
|----|-------|------|--------|
| #9436 | feat(skill-pool): sort skills by name or last updated | L | CLOSED |

This PR adds a sort dropdown to the Skill Pool toolbar, allowing users to organize skills by **Name** or **Last updated**, with toggle directionality.

### Open PRs Advancing
| PR | Title | Highlights |
|----|-------|------------|
| [#9595](https://github.com/agentscope-ai/QwenPaw/pull/9595) | fix(providers): keep shared Anthropic clients open until in-flight requests drain | Critical fix for concurrent/streaming `AsyncAnthropic` client lifecycle bugs |
| [#9594](https://github.com/agentscope-ai/QwenPaw/pull/9594) | fix(shell): decode mixed-encoding output and strip ANSI escape sequences | Addresses Windows UTF-8/CP936 encoding corruption |
| [#9593](https://github.com/agentscope-ai/QwenPaw/pull/9593) | fix(tools): omit intermediate text after attachments in compact batches | Fixes `run_tool_batch(last_only=True)` output ordering |
| [#9591](https://github.com/agentscope-ai/QwenPaw/pull/9591) | fix(sandbox): prevent inheritable AppContainer grants on sensitive Windows roots | Resolves #9579; fixes ACE inheritance breaking unrelated apps |
| [#9588](https://github.com/agentscope-ai/QwenPaw/pull/9588) | feat(providers): add AI API (aiapi.network) as built-in provider | New provider with three catalog models and model discovery |
| [#9589](https://github.com/agentscope-ai/QwenPaw/pull/9589) | feat(providers): add Voight as built-in provider | OpenAI-compatible gateway for Qwen, GLM, Mistral, Muse models |
| [#9583](https://github.com/agentscope-ai/QwenPaw/pull/9583) | perf(chats): batch history fork capability lookups | N+1 query elimination for session history operations |
| [#9585](https://github.com/agentscope-ai/QwenPaw/pull/9585) | feat(runtime): route subscriptions and delegated work through session messaging | Extends #9286 for multi-source event subscription |
| [#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417) | feat(console): add full-duplex voice chat with agent handoffs | Voice calls integrated with Console chat |

---

## 4. Community Hot Topics

### Most Active Issues (by comments)

| Issue | Title | Comments | Type | Analysis |
|-------|-------|----------|------|----------|
| [#9596](https://github.com/agentscope-ai/QwenPaw/issues/9596) | Console fails to start — ChunkLoadError, assets return 404 | 3 | Bug | Platform deployment issue; users cannot access deployed instances |
| [#9586](https://github.com/agentscope-ai/QwenPaw/issues/9586) | execute_shell_command mis-decodes mixed UTF-8/CP936 output | 2 | Bug | Windows-only encoding failure affects Chinese-language environments |
| [#9587](https://github.com/agentscope-ai/QwenPaw/issues/9587) | Suggest unified 85% WebP for screenshots instead of lossless PNG | 2 | Feature | Strong data: 67.7% size reduction; aligns with storage/bandwidth optimization trends |
| [#9579](https://github.com/agentscope-ai/QwenPaw/issues/9579) | Read-only mount ACE breaks unrelated Chromium/Electron apps | 2 | Bug | Security/sandboxing issue with Windows profile root mounts |
| [#9580](https://github.com/agentscope-ai/QwenPaw/issues/9580) | Plan mode + subagent slow performance | 2 | Question | User reports 122-minute task with 30 workers; significant UX concern |
| [#9143](https://github.com/agentscope-ai/QwenPaw/issues/9143) | Generic remote tool execution for Runtime | 2 | Proposal | Enterprise architecture proposal; builds on #8959 |

### Underlying Community Needs
- **Windows-first reliability**: Three issues (#9586, #9579, #9596) highlight Windows platform issues, suggesting a significant user base on that OS
- **Performance optimization**: Issues #9580 (slow subagent execution) and #9582 (5-13s session switches) indicate scalability concerns for larger deployments
- **Enterprise features**: Proposals #9143 and #9130 reflect enterprise users seeking advanced multi-tenant/runtime capabilities

---

## 5. Bugs & Stability

### Active Bugs (ranked by potential impact)

| Priority | Issue | Title | Fix PR Available? |
|----------|-------|-------|-------------------|
| 🔴 High | [#9596](https://github.com/agentscope-ai/QwenPaw/issues/9596) | Console fails to start on AgentScope Platform (ChunkLoadError, 404) | No |
| 🔴 High | [#9579](https://github.com/agentscope-ai/QwenPaw/issues/9579) | Read-only mount ACE breaks unrelated Chromium/Electron apps | Yes — [#9591](https://github.com/agentscope-ai/QwenPaw/pull/9591) |
| 🟡 Medium | [#9586](https://github.com/agentscope-ai/QwenPaw/issues/9586) | Shell command encoding corruption on Windows (CP936/UTF-8) | Yes — [#9594](https://github.com/agentscope-ai/QwenPaw/pull/9594) |
| 🟡 Medium | [#9592](https://github.com/agentscope-ai/QwenPaw/issues/9592) | run_tool_batch(last_only=True) returns text after attachment | Yes — [#9593](https://github.com/agentscope-ai/QwenPaw/pull/9593) |
| 🟡 Medium | [#9582](https://github.com/agentscope-ai/QwenPaw/issues/9582) | Session switch takes 5–13s on NFS-backed workspaces | Yes — [#9583](https://github.com/agentscope-ai/QwenPaw/pull/9583) |

### Regression/Regression Watch
- The AppContainer ACE issue (#9579) represents a **regression** from fixes in #5829, #5931, #7943, #8018; indicates complexity in Windows sandbox isolation
- No new regressions from recent releases reported today

---

## 6. Feature Requests & Roadmap Signals

### High-Engagement Feature Requests

| Issue | Title | Demand Signal | Likelihood of Inclusion |
|-------|-------|---------------|-------------------------|
| [#9587](https://github.com/agentscope-ai/QwenPaw/issues/9587) | Unified 85% WebP screenshots instead of PNG | Strong data (67.7% size reduction), clear rationale | High — easy win |
| [#9590](https://github.com/agentscope-ai/QwenPaw/issues/9590) | Keep deleting files 15 days after session deletion | Restores v2.3-previous behavior; configurable retention | Medium — behavior change |
| [#9584](https://github.com/agentscope-ai/QwenPaw/issues/9584) | Load tool schemas on demand + minimal context for delegated tasks | Architectural improvement; enables specialization | High — aligns with #9578 |
| [#9578](https://github.com/agentscope-ai/QwenPaw/issues/9578) | Reduce run_tool_batch prompt overhead | Performance + context window optimization | High — complementary to #9584 |
| [#9143](https://github.com/agentscope-ai/QwenPaw/issues/9143) | Generic remote tool execution capability | Enterprise implementation already exists | Medium — requires review |

### Roadmap Implications
- **Context efficiency**: Multiple issues (#9584, #9578) suggest the team is optimizing for token/context usage, likely preparing for next release
- **Enterprise parity**: #9143 and #9130 indicate upstream integration of enterprise features into open-source
- **Provider expansion**: Two new providers added today (AI API, Voight) suggests continued ecosystem growth

---

## 7. User Feedback Summary

### Pain Points Reported

| Category | Issue | User Description |
|----------|-------|------------------|
| **Platform Deployment** | #9596 | "Console cannot start, so version cannot be checked in UI" — deployed instance shows "Running" but assets return 404 |
| **Performance** | #9580 | 122-minute task with 30 workers; "writing 32.1min, review 38.9min, revision 2x min" — subagent orchestration overhead |
| **Performance** | #9582 | "Session switch takes ~5s for small/medium, 10–13s for large, ~28s for full history" on hosted NFS workspace |
| **Windows Compatibility** | #9586 | "mojibake when one captured output stream contains both UTF-8 and CP936 lines" |
| **Platform Stability** | #9579 | Unrelated Chromium/Electron apps broken by inherited AppContainer SID in DACL |

### Use Cases Highlighted
- **Enterprise multi-user**: Teams sharing Runtimes via Hub (#9130)
- **Scheduled automation**: Cron jobs with custom thinking levels (#8626)
- **Voice interaction**: Full-duplex voice chat with agent handoffs (#9417)
- **Delegated work**: Specialist agents needing minimal context (#9584)

### Satisfaction Indicators
- First-time contributors (RichardoMrMu, deepa-wagent, Dxin02, OPCI-2208-IVL, AskySoulace, Seenfinity, RahifMansoor) actively submitting PRs — healthy contributor pipeline
- Enterprise features being upstreamed suggests mature, production-hardened capabilities

---

## 8. Backlog Watch

### Issues Needing Maintainer Attention

| Issue | Age | Title | Status |
|-------|-----|-------|--------|
| [#9143](https://github.com/agentscope-ai/QwenPaw/issues/9143) | ~24 days | Generic remote tool execution for Runtime | 2 comments, awaiting review |
| [#9130](https://github.com/agentscope-ai/QwenPaw/issues/9130) | ~24 days | Migrate shared space to Hub team Runtime | 2 comments, awaiting review |
| [#8020](https://github.com/agentscope-ai/QwenPaw/issues/8020) | ~94 days | feat(providers): add cooldown to model fallback candidates | Open PR, under review |

### PRs Stalled or Needing Review

| PR | Age | Title | Size | Notes |
|----|-----|-------|------|-------|
| [#8480](https://github.com/agentscope-ai/QwenPaw/pull/8480) | ~65 days | fix(channels): control-command routing in quoted replies | M | Affects Feishu, QQ, WeChat, WeCom, DingTalk, OneBot, Yuanbao |
| [#8626](https://github.com/agentscope-ai/QwenPaw/pull/8626) | ~54 days | feat(crons): per-job thinking_level override | M | Useful for scheduled pipelines |
| [#8020](https://github.com/agentscope-ai/QwenPaw/pull/8020) | ~94 days | feat(providers): add cooldown to model fallback | XXXL | Large scope; addresses rate-limit resilience |

### Recommendation
Maintainers should prioritize reviewing:
1. **#9596** — Platform deployment breakage (high user impact)
2. **#9143/#9130** — Enterprise feature upstreaming (strategic value)
3. **#8020** — Model fallback cooldown (addresses production reliability)

---

*Digest generated from QwenPaw repository activity on 2027-01-01. Data sourced from GitHub issues and pull requests.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>Let me analyze the GitHub data provided for ZeroClaw and generate a structured project digest for 2027-01-01.

Key data points:
- Issues updated in last 24h: 50 (open/active: 45, closed: 5)
- PRs updated in last 24h: 50 (open: 45, merged/closed: 5)
- New releases: 0

Let me categorize and analyze the data:

**High Priority Issues (P1):**
1. #13331 - Security bug: OTP gated_actions, emergency-stop don't work (S2, risk:high)
2. #13848 - Shell tool argument checks miss equivalent forms (S0, risk:high)
3. #10673 - Persist failed ACP turns on daemon RPC path (P1)
4. #8766 - Add user-behavior E2E coverage for first-run setup (P1)
5. #10339 - Tracker: Implement accepted shell V1 approval policy (P1)
6. #11908 - System prompt size budget not enforced (P1)

**Security Issues:**
- #13331 - OTP, emergency-stop tools have no effect
- #13848 - Shell tool allowlist bypass
- #13586 - Advisory scan failed (multiple RUSTSEC advisories)
- #13509 - Advisory scan failed (RUSTSEC advisories)
- #13620 - Session transcript rewrites drop rows (S0, data loss risk)

**Bugs:**
- #13549 - Channel turns re-prefill conversation
- #11908 - System prompt budget not enforced
- #13786 - Skills dropped when max_system_prompt_chars exceeded
- #12396 - history_pruning config knobs are dead
- #13830 - Dashboard Sessions tab doesn't refresh


- #13898 - Remote config changes can't reload daemon
- #13522 - cron_run lacks recursion guard
- #13452 - Copy button for code blocks
- #13683 - WebUI saves chat_template_kwargs as string

**Feature Requests:**
- #5316 - SearXNG configuration and web-search failure recovery
- #10781 - Remove or implement inert context/history config keys
- #13577 - Add opt-in pre-turn decision model layer
- #11956 - Add Microsoft MXC sandbox backend
- #13761 - MySQL 8 official support

**PRs:**
Several large PRs from vrurg related to Goal Mode implementation (slices 7-12 of 17) are in progress, along with a release prep PR (#13917) for v0.9.2, session management improvements (#13861), and fixes for Telegram typing indicators (#13922) and Windows Qdrant test failures (#13918).

The remaining PRs include a fix to embed attribution headers for OpenRouter hosts (#13926), disabling backdrop blur on editable forms (#13925), native language alias support (#13052), shell approval security improvements (#13911), ACP terminal event handling (#13910), and a config warning for unsupported history pruning (#13906).

I need to verify which issues have been resolved in the last 24 hours. Looking at the closed items, I see #10891, #8766, #9511, #10659, and #13761 are all marked as CLOSED, but I should double-check their most recent updates to confirm they were closed in this timeframe.

Several issues were updated within the last 24 hours including #13549, #11908, #13331, and #13786, which shows recent activity on those items.

The roadmap tracking issue #12712 is the most active with 9 comments, followed by #5316 with 8 comments about SearXNG integration and search improvements. There's also a high-priority security issue flagged—#13848 involves shell tool argument validation bypass.

Looking at the project metrics, there's been substantial recent activity with 50 issues and 50 PRs updated in the past day, though no new releases have been published. The roadmap to v1.0.0 has garnered the most community engagement, while security vulnerabilities are dominating the critical attention areas.
</think>


# ZeroClaw Project Digest — 2027-01-01

## 1. Today's Overview

ZeroClaw is maintaining high velocity heading into the new year, with **50 issues and 50 PRs updated in the last 24 hours** across the monorepo. The project is actively preparing a **v0.9.2 release** (PR #13917), indicating continued maturity toward the v1.0.0 roadmap tracked in Issue #12712. Critical security work is underway, including fixes for shell allowlist bypasses and OTP/gate mechanism failures. The community is deeply engaged with Goal Mode V1 implementation, now at slice 12 of 17, suggesting a significant feature milestone is imminent. No new releases have shipped yet today, but the release PR is open and ready for merge.

---

## 2. Releases

**No new releases today.** A release PR is pending:

| PR | Version | Summary |
|----|---------|---------|
| [#13917](https://github.com/zeroclaw-labs/zeroclaw/pull/13917) | v0.9.2 | Version bump, release notes update for changes since v0.9.1 |

---

## 3. Project Progress

### Merged/Closed (Last 24h)

Five issues were closed recently, indicating completed work:

- **[#10891](https://github.com/zeroclaw-labs/zeroclaw/issues/10891)** — Carried channel provenance through runtime admission and steering (enhancement, security)
- **[#8766](https://github.com/zeroclaw-labs/zeroclaw/issues/8766)** — Added user-behavior E2E coverage for first-run setup (P1, quickstart)
- **[#9511](https://github.com/zeroclaw-labs/zeroclaw/issues/9511)** — Surfaced diff-aware Semgrep findings as PR advisory comments (CI, security)
- **[#10659](https://github.com/zeroclaw-labs/zeroclaw/issues/10659)** — Fixed budget-exceeded Code turn losing progress after session restore (bug, P1)
- **[#13761](https://github.com/zeroclaw-labs/zeroclaw/issues/13761)** — MySQL 8 official support added (feature, memory backend)

### Active PRs Advancing Key Features

| PR | Topic | Size | Key Change |
|----|-------|------|------------|
| [#13861](https://github.com/zeroclaw-labs/zeroclaw/pull/13861) | Session approval & recovery stack | XL | Matrix approval adapter integration, typed/reaction approval persistence |
| [#13917](https://github.com/zeroclaw-labs/zeroclaw/pull/13917) | Release v0.9.2 | S | Version bump, release notes |
| [#13911](https://github.com/zeroclaw-labs/zeroclaw/pull/13911) | Shell approval security fix | M | Stop reading approval from shell arguments; verify call ID and command at dispatch |
| [#13910](https://github.com/zeroclaw-labs/zeroclaw/pull/13910) | ACP terminal events | XL | Distinguish terminal events from model output |
| [#13922](https://github.com/zeroclaw-labs/zeroclaw/pull/13922) | Telegram typing refresh | S | Scope typing refresh to each chat individually |
| [#13052](https://github.com/zeroclaw-labs/zeroclaw/pull/13052) | Native-language agent aliases | XL | Support aliases like `审核助手` with collision detection |
| [#13918](https://github.com/zeroclaw-labs/zeroclaw/pull/13918) | Windows Qdrant test fixes | S | Resolve WSAEWOULDBLOCK and stack-overflow failures on Windows |

**Goal Mode V1 slices (slices 7–12 of 17):** PRs [#11884](https://github.com/zeroclaw-labs/zeroclaw/pull/11884)–[#11889](https://github.com/zeroclaw-labs/zeroclaw/pull/11889) are actively advancing, covering session-bound Goal commands, foreground turn boundaries, policy change fencing, tool result pairing, status localization, and lifecycle documentation.

---

## 4. Community Hot Topics

### Most-Discussed Issues

| # | Title | Comments | Link | Theme |
|---|-------|---------|------|-------|
| #12712 | Roadmap to v1.0.0 | 9 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) | Roadmap visibility; users want clarity on release timeline and priorities |
| #5316 | SearXNG config + web-search failure recovery | 8 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/5316) | Privacy-focused search, CAPTCHA handling for DuckDuckGo |
| #10891 | Channel provenance through runtime | 7 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/10891) | Security architecture: message provenance contracts |
| #10781 | Inert context/history config keys | 7 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) | Config dead code; users confused by settings that do nothing |
| #10673 | Persist failed ACP turns (daemon RPC) | 5 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/10673) | ZeroCode Code pane reliability |

**Analysis:** The community is focused on three themes: (1) **config clarity** — users are frustrated by inert settings that waste configuration effort; (2) **privacy & search reliability** — strong demand for SearXNG as a DuckDuckGo alternative; (3) **roadmap transparency** — the v1.0.0 tracker (#12712) is the most-discussed item, indicating users want visibility into the project's trajectory.

---

## 5. Bugs & Stability

Bugs are ranked by severity (S0 = data loss/security risk, S1 = workflow blocked, S2 = degraded behavior).

### Critical (S0–S1) — Require Immediate Attention

| Severity | # | Title | Risk | Link |
|----------|---|-------|------|------|
| **S0** | #13848 | Shell tool allowlist bypass — equivalent command forms slip through | HIGH | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13848) |
| **S0** | #13620 | Session transcript rewrites drop concurrent writer rows | HIGH | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13620) |
| **S1** | #10673 | Persist failed ACP turns on daemon RPC path | MEDIUM | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/10673) |
| **S1** | #10659 | Budget-exceeded Code turn loses visible progress after restore | HIGH | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/10659) *(closed, verify if fixed)* |

### High Priority (P1) Bugs

| # | Title | Risk | Link |
|---|-------|------|------|
| #11908 | System prompt size budget not enforced (unlimited default) | MEDIUM | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/11908) |
| #13331 | OTP gated_actions, emergency-stop have no effect | HIGH | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13331) |

### Notable Bugs (S2–S3)

| # | Title | Link |
|---|-------|------|
| #13786 | Skills silently dropped when max_system_prompt_chars exceeded | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13786) |
| #13549 | Channel turns re-prefill entire conversation on every message | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13549) |
| #13830 | Dashboard Sessions tab doesn't refresh after channel turns | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13830) |
| #13898 | Remote config changes cannot reload daemon | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13898) |
| #13522 | cron_run lacks recursion guard during prompt-cron execution | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13522) |

**Fix PRs exist for:**
- Shell approval security ([#13911](https://github.com/zeroclaw-labs/zeroclaw/pull/13911))
- ACP terminal event handling ([#13910](https://github.com/zeroclaw-labs/zeroclaw/pull/13910))

---

## 6. Feature Requests & Roadmap Signals

### High-Impact Feature Requests

| # | Title | Priority | Link | Outlook |
|---|-------|----------|------|---------|
| #5316 | SearXNG privacy-focused search + CAPTCHA detection | P2 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/5316) | Likely in near-term; 8 comments, active discussion |
| #11956 | Microsoft MXC sandbox backend (native Windows) | P2 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/11956) | Expands Windows support story |
| #13577 | Pre-turn decision model layer for routing | — | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13577) | Novel routing architecture; opt-in design |
| #13585 | Vector/hybrid recall for PostgreSQL memory backend | — | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13585) | Improves memory semantic search |
| #13452 | Copy button for code blocks in dashboard chat | S3 | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13452) | Small UX win, easy to implement |

### Active Trackers (Implementation Batches)

| # | Title | Focus Area |
|---|-------|------------|
| #12712 | Roadmap to v1.0.0 | Master tracker for release order and dates |
| #10339 | Shell V1 approval policy implementation | Security policy enforcement |
| #10405 | Session-scoped prompt attachments | Prompt mutation, approval, lifecycle |
| #10570 | Memory continuity for ACP sessions | Durable chat sessions |
| #12669 | Gemini provider modernization | Migrate off retired Gemini CLI/Code Assist OAuth |

---

## 7. User Feedback Summary

### Pain Points Identified from Issues

1. **Configuration confusion:** Users set `history_pruning.keep_recent`, `collapse_tool_results`, `context_compression.*` expecting reduced token usage, but nothing happens (Issues [#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781), [#12396](https://github.com/zeroclaw-labs/zeroclaw/issues/12396)). This erodes trust in the config system.

2. **System prompt budget defaults are unsafe:** Default `max_system_prompt_chars = 0` (unlimited) causes skills to be silently dropped when all tools are enabled (Issues [#11908](https://github.com/zeroclaw-labs/zeroclaw/issues/11908), [#13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786)). Users experience degraded agent behavior with no clear error.

3. **Security controls not working as documented:** OTP `gated_actions`, `tool-freeze`, `domain-block`, and `forbidden_commands` fail silently (Issue [#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331)). Users relying on these for sandboxing are unprotected.

4. **Remote config workflow broken:** Changing config from SSH/CLI cannot reload the daemon; error message references nonexistent `zeroclaw reload` command (Issue [#13898](https://github.com/zeroclaw-labs/zeroclaw/issues/13898)).

5. **Search reliability:** Current DuckDuckGo integration lacks CAPTCHA handling, causing autonomous agents to fail silently on web search tasks (Issue [#5316](https://github.com/zeroclaw-labs/zeroclaw/issues/5316)).

### Positive Signals

- **First-run setup coverage:** E2E tests for onboarding (Issue [#8766](https://github.com/zeroclaw-labs/zeroclaw/issues/8766) closed) suggest improved new-user experience.
- **Native language aliases:** Support for `审核助手`-style aliases (PR [#13052](https://github.com/zeroclaw-labs/zeroclaw/pull/13052)) addresses international user needs.
- **MySQL 8 official support:** Closed feature request (#13761) signals expanded database compatibility.

---

## 8. Backlog Watch

### Long-Unanswered or Stalled Issues Needing Maintainer Attention

| # | Title | Age | Link | Concern |
|---|-------|-----|------|---------|
| #5316 | SearXNG + web-search recovery | ~9 months | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/5316) | High community interest (8 comments); stalled? |
| #10781 | Inert context/history config keys | ~4 months | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) | User confusion; needs decision: implement or remove |
| #11956 | Microsoft MXC sandbox backend | ~3 months | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/11956) | Windows enterprise use case; no response |
| #13577 | Pre-turn decision model layer | ~10 days | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13577) | Architectural proposal; needs RFC review |

### Dependency/Security Alerts Requiring Resolution

| # | Title | Link |
|---|-------|------|
| #13586 | Advisory scan failed — 2026-12-22 (RUSTSEC-2026-0691 through 0704) | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) |
| #13509 | Advisory scan failed — 2026-12-19 (RUSTSEC-2026-0691 through 0693) | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/13509) |

**Action recommended:** Address RUSTSEC advisories urgently; multiple high-severity Rust security advisories are pending.

### Large Draft PRs Needing Review

| # | Title | Size | Age | Link |
|---|-------|------|-----|------|
| #11889 | Goal Mode V1 — slice 12 (docs: lifecycle & ownership) | XL | ~3 months | [PR](https://github.com/zeroclaw-labs/zeroclaw/pull/11889) |
| #11888 | Goal Mode V1 — slice 11 (test: cross-surface conformance) | XL | ~3 months | [PR](https://github.com/zeroclaw-labs/zeroclaw/pull/11888) |
| #11887 | Goal Mode V1 — slice 10 (localize status, task totals) | XL | ~3 months | [PR](https://github.com/zeroclaw-labs/zeroclaw/pull/11887) |

**Insight:** The Goal Mode V1 series has been in draft for ~3 months (slices 7–12 of 17). Maintainer review and merge coordination is needed to deliver this major feature.

---

*Digest generated for zeroclaw-labs/zeroclaw on 2027-01-01. Data sourced from GitHub issue and PR activity over the preceding 24 hours.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*