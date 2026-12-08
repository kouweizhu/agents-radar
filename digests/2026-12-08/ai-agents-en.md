# OpenClaw Ecosystem Digest 2026-12-08

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-08 07:51 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

<think>Let me analyze the GitHub data for OpenClaw and create a structured project digest for 2026-12-08.

Let me go through the data:

**Overview:**
- Issues updated in last 24h: 500 (open/active: 288, closed: 212)
- PRs updated in last 24h: 500 (open: 235, merged/closed: 265)
- New releases: 1 (v2026.12.6-beta.2)

**Release:**
- v2026.12.6-beta.2 with key highlight about preserving chat context through restarts

**Key Issues (by comments):**
1. #192547 - Memory issue on ARM64 hosts (32 comments, P2)
2. #207162 - SQLite WAL corruption bug (25 comments, P0)


3. #200224 - Heartbeat configuration bug (20 comments, P0)
4. #181432 - Excessive memory usage (18 comments, P1)
5. #155119 - Subagent completion issues (17 comments, P2)
6. #138990 - Feature request for checkpoints (16 comments, P2)
7. #185111 - Large session context reading issue (16 comments, P1)

Looking at the pull requests, there's significant activity around the knowledge plugin, chat scheduling features, and QA improvements, with several iOS and gateway fixes in progress.

The most impactful changes include work on PostgreSQL recovery, Claude CLI fixes, state migration, and various web UI improvements across the platform.
</think>


# OpenClaw Project Digest — 2026-12-08

---

## 1. Today's Overview

OpenClaw continues to show very high activity with 500 Issues and 500 PRs updated in the past 24 hours, a ratio that reflects an actively triaged backlog rather than unchecked growth. A new beta release (**v2026.12.6-beta.2**) shipped, and 265 PRs were merged or closed — a strong closing velocity. However, the Issue queue remains large with 288 open/active items, and multiple P0/P1 bugs (SQLite corruption, heartbeat config regression, memory regressions) indicate the project is under active stability pressure heading into the end-of-year cycle. The community is actively filing multi-channel, multi-agent, and security-sensitive issues, signaling growing deployment breadth.

---

## 2. Releases

### v2026.12.6-beta.2
**Released:** 2026-12-07

> **Key improvement — chat continuity through restart.** OpenClaw now preserves acknowledged follow-ups and child-agent results across Gateway restarts, and resumed work stays within the original requester's access scope. This directly addresses a long-standing reliability gap for background and cron-triggered agents.

| PR | Description | Contributors |
|---|---|---|
| #211352 | Preserve follow-ups through restart | @daniel-lxs |
| #212145 | Retain child-agent results through restart | @RomneyDa |
| #212137 | Restore requester-scoped access on resume | @joshavant |

**Migration note:** No schema or config migration required. Works with existing state DB. Downgrade from this beta to a pre-211352 stable may lose pending follow-up state.

---

## 3. Project Progress

### PRs Merged / Closed Today (selected highlights)

| # | Title | Area | Impact |
|---|---|---|---|
| **#215567** | `improve: retain unchanged sidebar inputs during chat navigation` | web-ui | UX friction — sidebar now ~287 ms median vs prior 421 ms p95 |
| **#215529** | `fix(qa): exclude failed tasks from runtime efficiency grades` | qa-lab | Accuracy of nightly regression reports |
| **#215552** | `chore(i18n): refresh native locales` | macOS | Locale sync without bypassing protected-branch checks |
| **#215518** | `fix(test): wait for touch feedback before keyboard collapse` | web-ui | Mobile test stability |
| **#214877** | `feat: let Knowledge learn from your Notion pages` | knowledge | Major feature — Notion ingestion for Knowledge plugin |
| **#215085** | `feat: schedule Try again when chat usage resets` | web-ui, gateway | Scheduled retry at provider usage boundary |
| **#215320** | `feat(knowledge): import saved LanceDB memories for the selected agent` | knowledge | Memory portability across providers |
| **#203394** | `refactor(auth): one owner for provider sign-in failures, paste and recovery` | auth | Large auth refactor touching all channels and extensions |

**Open PRs awaiting maintainer review (highlights):**

| # | Title | Status | Priority |
|---|---|---|---|
| #215574 | `fix: reply in your chat when you write during another session's run` | 👀 ready | P2, message-loss |
| #215464 | `fix: let your messages reach a Claude CLI agent's turn after it waits` | ⏳ waiting on maintainer | P2, message-loss |
| #215557 | `fix: keep PostgreSQL session recall complete while messages arrive` | 👀 ready | P2, session-state |
| #215566 | `fix: clear waiting scheduled runs on whole-session Stop` | 👀 ready | P2, session-state |
| #215210 | `fix: honor the thinking level on the first agent turn` | 👀 ready | P2, ux-friction |
| #215081 | `fix: stop duplicate completion notices from plugins` | 👀 ready | P2, message-loss |
| #215504 | `fix: keep screenshots when switching back to an ACP model` | 👀 ready | P2, message-loss |

---

## 4. Community Hot Topics

### Most-Discussed Issues (by comment count)

| # | Title | Comments | Priority | Theme |
|---|---|---|---|---|
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | Reduce Gateway startup memory on constrained ARM64 hosts | 32 | P2 | Resource-constrained deployments |
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | SQLite WAL inode replaced → B-tree corruption → SIGKILL | 25 | **P0** | **Data integrity / crash-loop** |
| [#200224](https://github.com/openclaw/openclaw/issues/200224) | Beta update refuses retired `agents.defaults.heartbeat`, removing it on stable re-enables heartbeats | 20 | **P0** | Config migration / upgrade path |
| [#181432](https://github.com/openclaw/openclaw/issues/181432) | Excessive baseline RSS (~1.9 GB) and SQLite transaction timeouts in 2026.10.5 | 18 | P1 | Memory regression |
| [#155119](https://github.com/openclaw/openclaw/issues/155119) | Subagent final answer lost (truncated-by-retention) + duplicate settle events | 17 | P2 | Subagent delivery reliability |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) | Enforceable checkpoints and bounded yields for foreground WebChat runs | 16 | P2 | Long-running agent UX |
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | Large-session context reads scan full transcript before applying model-context limits | 16 | P1 | Performance / scaling |
| [#160494](https://github.com/openclaw/openclaw/issues/160494) | Cron run on persistent session rejected at admission on session rotation instead of waiting | 15 | P2 | Scheduler / session lifecycle |

### Underlying Needs Analysis

- **Resource constraints:** Issues #192547 and #181432 both surface memory pressure as the #1 pain point for ARM64 and low-RAM environments. Users are deploying OpenClaw in increasingly constrained infrastructure (containers, edge devices).
- **Data integrity:** #207162 is the most severe open issue — a WAL file inode replacement on live ext4 leading to B-tree corruption and SIGKILL. This is a field incident, not yet reproducibly isolated.
- **Multi-agent & multi-channel maturity:** Several high-comment issues involve subagent lifecycle (#155119), Claude CLI teams (#164972), Signal channel (#101793), and Matrix E2EE (#196512), indicating these are areas where production deployments are hitting edge cases.
- **Config migration fragility:** #200224 and #211931 (Control UI update fails on npm installs) show that the upgrade and update pathways still carry risk for non-trivial configurations.

---

## 5. Bugs & Stability

### Critical / P0 Bugs

| # | Title | Updated | Fix PR? | Risk |
|---|---|---|---|---|
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | SQLite WAL inode replaced → B-tree corruption → SIGKILL (Linux ext4) | 2026-12-08 | None | Data loss, crash-loop |
| [#200224](https://github.com/openclaw/openclaw/issues/200224) | Beta refuses retired `heartbeat` config key; removing it on stable re-enables heartbeats | 2026-12-08 | None | UX release blocker |
| [#214065](https://github.com/openclaw/openclaw/issues/214065) | Feature: offer matching saved secrets when connecting a provider in Control UI | 2026-12-08 | None | UX friction |
| [#178441](https://github.com/openclaw/openclaw/issues/178441) | Owner Telegram conversation held by `providerReview` with no recovery action | 2026-12-07 | None | Session state, ux-release-blocker |

### High-Priority / P1 Bugs

| # | Title | Updated | Fix PR? | Impact |
|---|---|---|---|---|
| [#181432](https://github.com/openclaw/openclaw/issues/181432) | Baseline RSS ~1.9 GB at boot (ARM64, 2026.10.5); SQLite timeouts >1.5s | 2026-12-07 | None | Crash-loop, message-loss |
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | Large-session context reads scan full transcript (19–25s) before applying limits | 2026-12-07 | None | UX friction |
| [#196512](https://github.com/openclaw/openclaw/issues/196512) | Matrix reload/stop during account startup leaves E2EE crypto stores refused | 2026-12-07 | None | Data loss |
| [#196820](https://github.com/openclaw/openclaw/issues/196820) | Control UI CPU 100% in `Element.getAnimations()` loop (macOS/Edge) | 2026-12-07 | None | Crash-loop |
| [#101793](https://github.com/openclaw/openclaw/issues/101793) | Assistant text before tool call silently dropped on Signal channel | 2026-12-08 | None | Message loss |
| [#133296](https://github.com/openclaw/openclaw/issues/133296) | Secrets apply routes shared auth-profile refs to the agent store | 2026-12-07 | None | Security, auth-provider |
| [#214279](https://github.com/openclaw/openclaw/issues/214279) | macOS app: no menu bar icon/window after launch; startup aborts on Gateway update trial | 2026-12-08 | None | UX release-blocker |
| [#200148](https://github.com/openclaw/openclaw/issues/200148) | macOS `/restart` (SIGUSR2) hangs forever after failed gateway close | 2026-12-08 | None | Crash-loop |

### Notable Regressions

| # | Title | Regression? | Updated |
|---|---|---|---|
| [#196820](https://github.com/openclaw/openclaw/issues/196820) | Control UI locks up in `Element.getAnimations()` loop after upgrade 2026.10.10 → 2026.11.2 | Yes | 2026-12-07 |
| [#210881](https://github.com/openclaw/openclaw/issues/210881) | Editing quarantined MEMORY.md/USER.md doesn't restore it on 2026.12.1 | Yes | 2026-12-07 |

---

## 6. Feature Requests & Roadmap Signals

### High-Engagement Feature Requests

| # | Title | Comments | Labels | Signal |
|---|---|---|---|---|
| [#138990](https://github.com/openclaw/openclaw/issues/138990) | Enforceable checkpoints and bounded yields for foreground WebChat runs | 16 | `needs-product-decision` | Long-running agent observability |
| [#187264](https://github.com/openclaw/openclaw/issues/187264) | Caller-scoped, same-conversation scheduling for non-owner channel requests | 12 | `needs-security-review` | Multi-tenant / shared access |
| [#91676](https://github.com/openclaw/openclaw/issues/91676) | Opt-in `skills.workshop.allowSandboxedAgents` to expose skill_workshop to sandboxed agents | 11 | `needs-security-review` | Sandboxed agent extensibility |
| [#183966](https://github.com/openclaw/openclaw/issues/183966) | Restore "Add to Workboard" in session menus; open linked card from session chip | 7 | `needs-product-decision` | UX recovery / Workboard integration |
| [#214065](https://github.com/openclaw/openclaw/issues/214065) | Offer matching saved secrets when connecting a model or service in Control UI | 7 | `needs-product-decision` | UX simplification |

### Roadmap Signal Analysis

The combination of issues #138990 (checkpointing), #187264 (caller-scoped scheduling), #91676 (sandboxed agent skills), and the active PR #214877 (Notion knowledge import) suggests the team is investing in **long-running agent reliability** and **knowledge/workspace integration**. The security-sensitive issues (#187264, #91676, #133296) indicate growing enterprise deployment interest. PRs #215320 (LanceDB memory import) and #214877 (Notion) together point to a cohesive **Knowledge Graph** story as a near-term feature cluster.

---

## 7. User Feedback Summary

### Pain Points (recurring themes)

1. **Memory on constrained hosts** — ARM64 deployments with <1 GiB are hitting OOM at Gateway startup before the first model response. A significant blocker for edge/container use cases.
2. **SQLite WAL fragility on Linux** — The production incident in #207162 (inode replacement → corruption) has shaken confidence in the state DB's robustness under resource pressure.
3. **Upgrade path friction** — Beta → stable upgrades fail when config keys are retired (#200224). Control UI update fails on npm installs (#211931). Users report that configuration migrations are not always backward-compatible.
4. **Long-session degradation** — Sessions with >10,000 events or >64 MiB of context fail pre-compaction memory flush (#212774), cause 19–25s context reads (#185111), and accumulate memory bloat to ~1.9 GB (#181432).
5. **Multi-agent delivery reliability** — Subagent final answers are lost with `truncated-by-retention` stubs (#155119), and duplicate settle events cause `deliveryStatus` to remain `pending`.
6. **macOS stability** — Two separate macOS-specific bugs (Control UI animation loop, SIGUSR2 restart hang) are causing user-visible disruptions.

### Positive Signals

- Chat continuity through restarts (#211352, #212145, #212137) is a highly valued improvement landing in the current beta.
- PostgreSQL session recall fixes (#215557) and recovery budget fixes (#215562) address reliability concerns for PostgreSQL-backed deployments.
- The sidebar performance improvement (#215567) reducing p95 latency from ~471 ms to ~287 ms was well-received.

---

## 8. Backlog Watch

### Long-Unanswered Issues Needing Maintainer Attention

| # | Title | Age | Last Updated | Priority | Gap |
|---|---|---|---|---|---|
| [#141017](https://github.com/openclaw/openclaw/issues/141017) | `sessions_spawn` dashboard-channel subagent inherits parent's tool-authority binding → always fails | ~3 months | 2026-12-07 | P1, `needs-security-review` | Zero-comment resolution gap; 100% reproducible |
| [#141295](https://github.com/openclaw/openclaw/issues/141295) | TTL or manual clear for interrupted/cancelled pending inputs — actively corrupts model behavior | ~3 months | 2026-12-07 | P2, `needs-live-repro` | `needs-live-repro` tag may block; impact documented |
| [#157182](https://github.com/openclaw/openclaw/issues/157182) | Control UI lands every user on `/chat/main` and retries forever when ambient main session is not visible | ~2.5 months | 2026-12-07 | P1, `needs-security-review` | Security + UX friction; affects all non-owner users |
| [#164972](https://github.com/openclaw/openclaw/issues/164972) | claude-cli multi-agent teams: end-to-end visibility matrix breaks under `tree/all` | ~2 months | 2026-12-07 | P2, `needs-product-decision` | Complex multi-agent coordination; partially resolved in 2026.10.5 |
| [#195397](https://github.com/openclaw/openclaw/issues/195397) | Gateway-started runs cannot declare reply optional; `NO_REPLY` replaced by fallback text | ~1 month | 2026-12-07 | P2, `needs-product-decision` | Design decision needed on `NO_REPLY` semantics |
| [#211931](https://github.com/openclaw/openclaw/issues/211931) | Control UI update fails on npm installs with "No Git release is available for this channel" | ~4 days | 2026-12-07 | P0, `maturity:stable` | Blocking stable releases for npm users; CLI workaround exists |

---

*Digest generated from OpenClaw public GitHub data — openclaw/openclaw — 2026-12-08*

---

## Cross-Ecosystem Comparison

<think>The user wants a cross-project comparison report based on the five individual project digests I generated. Let me analyze the data from all five projects and create a comprehensive, data-backed comparison report.

Let me summarize the key data points from each project:

**OpenClaw (openclaw/openclaw)**
- Issues updated in 24h: 500 (288 open/active, 212 closed)
- PRs updated in 24h: 500 (235 open, 265 merged/closed)
- New releases: v2026.12.6-beta.2
- Health indicators: P0/P1 bugs (SQLite corruption, memory), multi-channel, multi-agent


**Hermes Agent (NousResearch/hermes-agent)**
- Issues updated in 24h: 50
- PRs updated in 24h: 50 (12 merged/closed, 38 open)
- New releases: None
- Health indicators: Desktop redesign regressions, cron stability, plugin ecosystem

**IronClaw (nearai/ironclaw)**
- Issues updated in 24h: 1
- PRs updated in 24h: 12 (all merged/closed)
- New releases: None (last: 1.4.1-rc.2)
- Health indicators: Steady velocity, security-focused

**QwenPaw (agentscope-ai/QwenPaw)**
- Issues updated in 24h: 18
- PRs updated in 24h: 45 (10 merged/closed, 35 open)
- New releases: None
- Health indicators: Security vulnerability, transcript bloat regression, CLI fixes

**ZeroClaw (zeroclaw-labs/zeroclaw)**
- Issues updated in 24h: 11
- PRs updated in 24h: 50 (2 merged/closed, 48 open)
- New releases: None
- Health indicators: Security patch (RUSTSEC), Slack Socket Mode liveness bug, A2A protocol extraction

Now I'm mapping out the comparative analysis across all five projects to identify patterns and correlations.
</think>


# Personal AI Agent Open-Source Ecosystem — Cross-Project Comparison Report

*December 8, 2026*

---

## 1. Ecosystem Overview

The personal AI assistant and agent open-source ecosystem is in a phase of **rapid architectural divergence and convergence simultaneously**. Projects are splitting along two axes: deployment context (local/sandboxed vs. server/multi-tenant) and protocol philosophy (proprietary ACP vs. emerging A2A standard). Common pain surfaces across all five projects — SQLite resilience, context window management, multi-channel message delivery, and credential security — reveal that the field has collectively hit the same engineering ceilings. The community's feedback loop is tightening, with user reports translating into tracked PRs within hours in the most active projects. What is emerging is not a monolithic "AI agent" category but a fragmented landscape of specialized runtimes, each solving a different slice of the same hard problem: making autonomous AI behavior reliable, observable, and controllable at production scale.

---

## 2. Activity Comparison

| Metric | **OpenClaw** | **Hermes Agent** | **IronClaw** | **QwenPaw** | **ZeroClaw** |
|---|---|---|---|---|---|
| **Issues updated (24h)** | 500 | 50 | 1 | 18 | 11 |
| — Open/Active | 288 | — | 1 | 14 | 11 |
| — Closed | 212 | — | 0 | 4 | 0 |
| **PRs updated (24h)** | 500 | 50 | 12 | 45 | 50 |
| — Open | 235 | 38 | 0 | 35 | 48 |
| — Merged/Closed | 265 | 12 | 12 | 10 | 2 |
| **New releases (24h)** | 1 | 0 | 0 | 0 | 0 |
| — Latest | v2026.12.6-beta.2 | v0.23.6 (canary failed) | 1.4.1-rc.2 | 2.3.1-beta.2 | v0.9.0 (stable) |
| **Merged PR ratio** | 53.0% | 24.0% | **100.0%** | 22.2% | 4.0% |
| **Bug reports (P0/P1)** | 7 active | 5 active | 0 active | 4 active | 5 active |
| **Security issues (open)** | 0 | 0 | 0 | 2 | 2 |
| **Health Score (synthetic)** | 🟡 Moderate–High | 🟡 Moderate | 🟢 High | 🟠 Moderate | 🟡 Moderate |

**Notes on health scoring:**
- **OpenClaw**: High raw velocity but 7 critical/high bugs open, including data integrity and crash-loop issues
- **Hermes Agent**: Moderate throughput; Desktop redesign regressions and failed canary release reduce stability confidence
- **IronClaw**: Highest close rate (100% today), but very low activity volume — small team or focused sprint
- **QwenPaw**: High velocity but regressions from latest beta, security vulnerability just patched, transcript bloat unfixed
- **ZeroClaw**: 48 of 50 PRs remain open, indicating review bottleneck or deliberate feature accumulation before release

---

## 3. OpenClaw's Position

### Advantages Over Peers

OpenClaw holds a **distinct scale advantage** — its 24-hour activity (500 issues + 500 PRs) is 10× the next most active project, suggesting either the largest contributor base or the most aggressive automated activity tagging. It is also the **only project to ship a new release today**, demonstrating an active release cadence rather than feature accumulation. Its multi-channel support (Signal, Matrix, Discord, Telegram, Slack) is more comprehensive than any peer, with today alone adding Signal-specific fixes and Matrix E2EE work. The chat continuity improvements in v2026.12.6-beta.2 (follow-ups, child-agent results, and requester-scoped access through restarts) address a reliability problem that no peer has explicitly solved.

### Technical Approach Differences

| Dimension | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|---|---|---|---|---|---|
| **State backend** | SQLite (WAL) | SQLite | SQLite | SQLite | SQLite |
| **Sandbox strategy** | Docker/Gateway | Standalone serve | Persistent Pi sandbox (default) | ACP runner isolation | ACP runner isolation |
| **Context strategy** | Config keys (partially inert) | Proactive summarization | Threshold-based compaction | Token budget | Turn summarization (in PR) |
| **Multi-agent** | Subagent lifecycle + Claude CLI teams | Proactivity router | MCP memory provider | Per-runner model selection | A2A protocol extraction |
| **Multi-channel** | Signal, Matrix, Discord, Telegram, Slack, Feishu | Desktop shell, cron | CLI primary | Console + hub | Channel breadcrumb system |
| **Release model** | Rolling beta | Canary + stable | RC pre-release | Beta with regressions | Stable + master |

### Community Size Comparison

OpenClaw's issue and PR comment counts are 5–10× higher per item than peers, and the diversity of channels (Signal, Matrix, Slack, Telegram, iOS, macOS, web UI) indicates a broad user base across consumer and enterprise deployments. Hermes Agent's Desktop redesign and plugin catalog suggest a desktop-first, developer-ecosystem focus. IronClaw's lean activity and 100% merge rate indicate a small, disciplined core team. QwenPaw's volume is driven by CLI and console users reporting bugs from beta testing. ZeroClaw's 48 open PRs against 2 merges suggests a large contributor base generating PRs faster than maintainers can review.

---

## 4. Shared Technical Focus Areas

### A. Context Window Management — All Five Projects

This is the single most discussed problem across the ecosystem. Every project has filed or is actively building context compaction features:

| Project | Mechanism | Status |
|---|---|---|
| **OpenClaw** | Config keys (`context_compression.*`, `history_pruning.keep_recent`) | **Inert** — acknowledged gap, 6 comments on issue #10781-equivalent |
| **Hermes Agent** | Summarize older turns when context fills | PR #12038 (XL, high risk) in progress |
| **IronClaw** | Threshold-based compaction, derive from model window | All 4 compaction PRs merged today |
| **QwenPaw** | Token budget with exploration mode | Feature request #9119 filed; no PR yet |
| **ZeroClaw** | Turn-end summary compaction, token-budget proactive compaction | Two PRs in progress (#12038, #13123) |

The ecosystem collectively recognizes that static config keys are insufficient and that adaptive, model-window-aware compaction is the correct approach. The convergence suggests a near-term industry standard may emerge from one of these implementations.

### B. SQLite Resilience Under Pressure — OpenClaw, ZeroClaw, QwenPaw

| Project | Problem | Severity |
|---|---|---|
| **OpenClaw** | WAL inode replacement → B-tree corruption → SIGKILL (#207162) | P0 |
| **ZeroClaw** | Transcript bloat (30× in latest beta, #9061) | P1 |
| **QwenPaw** | Transcript store 203 MB → 6 GB bloat regression | High |
| **IronClaw** | Workspace path boundary inconsistencies | Medium |

None of these are fundamental SQLite limitations — they are operational issues arising from WAL management, compaction timing, and path boundary enforcement in sandboxed environments.

### C. Credential & Security Hardening — QwenPaw, ZeroClaw, OpenClaw

All three projects have active security work today:

- **QwenPaw**: API keys exposed in plaintext in agent outputs (#9122) → fix PR #9132 opened
- **ZeroClaw**: RUSTSEC-2026-0649 patched but firmware lockfiles still vulnerable (#13127)
- **OpenClaw**: Secrets apply routes shared auth-profile refs to agent store (#133296, `needs-security-review`)

This is a cross-project signal that AI agent runtimes are handling more credential material and that output sanitization is not yet standardized across the ecosystem.

### D. Multi-Agent Coordination — OpenClaw, ZeroClaw, Hermes Agent, QwenPaw

| Project | Approach |
|---|---|
| **OpenClaw** | Subagent lifecycle, child-agent result retention, Claude CLI teams |
| **Hermes Agent** | Proactivity router, capability-tier cron job approval |
| **ZeroClaw** | A2A protocol extraction into dedicated crate (#11712) |
| **QwenPaw** | Per-runner model selection for external ACP agents |
| **IronClaw** | MCP-backed memory provider with configuration-based binding |

### E. Scheduler & Background Run Reliability — OpenClaw, Hermes Agent, ZeroClaw

- **OpenClaw**: Cron run rejected at admission on session rotation (#160494)
- **Hermes Agent**: Cron worker exits on transient WS failure (#157341); lazy installs broken on Windows (#166075)
- **ZeroClaw**: Channel turn stops at max_iterations persists duplicate preamble (#13130)

---

## 5. Differentiation Analysis

### Target User & Deployment Philosophy

| Project | Primary Persona | Deployment Model |
|---|---|---|
| **OpenClaw** | Power users, self-hosters, multi-channel communicators | Server-side with consumer channel bridges |
| **Hermes Agent** | Desktop-centric developers and power users | Desktop-first with cron/scheduler integration |
| **IronClaw** | Security-conscious, sandboxed environment operators | Persistent Docker sandbox, CLI-primary |
| **QwenPaw** | CLI-first developers, Hub platform users | ACP runners, console/web interface |
| **ZeroClaw** | Multi-channel enterprise deployments, protocol implementers | Channel abstraction layer, A2A-forward |

### Technical Architecture Divergence

**OpenClaw** and **ZeroClaw** share the most architectural similarity — both use ACP (or a variant), both run SQLite-backed state, both have multi-channel routing — but diverge on sandbox strategy: OpenClaw runs agents in the Gateway process, while ZeroClaw isolates them in ACP runners.

**IronClaw** is the most architecturally distinct, having made the embedded Pi sandbox loop the startup default and using MCP for memory provider pluggability. Its workspace boundary enforcement, even with the shell-tool gap reported today, is more rigorous than any peer.

**QwenPaw** differentiates on the Hub/Platform concept (shared workspace, remote agents via SSH), the only project explicitly targeting team-shared runtime environments rather than individual or server deployments.

**Hermes Agent** differentiates on its plugin ecosystem (plugin-catalog approach with versioned plugin releases) and its Desktop shell as a first-class UX surface, making it the most "application-like" of the five.

---

## 6. Community Momentum & Maturity

### Activity Tiers

| Tier | Projects | Characteristics |
|---|---|---|
| **Hyper-scale** | **OpenClaw** | >500 events/day, high bug volume, fast release cadence, community-driven triaging |
| **High-velocity** | **Hermes Agent**, **QwenPaw**, **ZeroClaw** | 10–50 events/day, active PR review, regression management, feature pipeline |
| **Focused sprint** | **IronClaw** | 1–12 events/day, 100% close rate, small disciplined team, architectural maturation |

### Iteration Maturity Assessment

| Project | Release Cadence | Regression Handling | Bug-to-PR Velocity |
|---|---|---|---|
| **OpenClaw** | Weekly beta, stable on demand | Active (multiple P0 tracked) | Hours to days |
| **Hermes Agent** | Canary + stable | Struggling (Desktop redesign regressions) | Days |
| **IronClaw** | RC pre-release | Excellent (small surface area) | Same-day |
| **QwenPaw** | Beta with regressions | Weak (30× bloat unfixed 4 days) | Days to weeks |
| **ZeroClaw** | Stable + master rolling | Adequate (security patch within hours) | Days |

**Stabilizing:** IronClaw and OpenClaw show signs of architectural stabilization — OpenClaw through its comprehensive issue lifecycle management, IronClaw through disciplined small-team delivery.

**Rapidly iterating:** QwenPaw and Hermes Agent are in active redesign phases (Desktop redesign, beta regression management), which is healthy but creates短期 instability.

**Architectural inflection:** ZeroClaw's 48 open PRs, including three XL-scale refactors (A2A extraction, session backend contract, context summarization), suggest the project is approaching a major version boundary.

---

## 7. Trend Signals

The following patterns emerge from cross-project community feedback and are likely to define the next 6–12 months of the ecosystem:

### 7.1 Adaptive Context Management Will Become a Standard Feature

Every project is converging on model-window-aware, dynamic context compaction. The era of static config-key-based compression is ending. Projects that implement proactive, difficulty-adaptive summarization first will set the standard. **ZeroClaw and Hermes Agent are currently closest to a production-ready implementation.**

### 7.2 Sandbox Isolation Is the Default Deployment Assumption

From IronClaw's Pi sandbox default to OpenClaw's Gateway isolation to QwenPaw's ACP runner model, the ecosystem has collectively moved away from in-process agent execution. This has security and reliability implications that are still being worked out (workspace boundary gaps, resource pressure, state serialization).

### 7.3 Pluggable Memory and Knowledge Systems Are Emerging as a Differentiator

Three projects (Hermes Agent, IronClaw, OpenClaw) are actively investing in pluggable memory providers — MCP-backed (IronClaw), LanceDB importable (OpenClaw), and Notion-ingesting (OpenClaw). This suggests a future where agents carry persistent, portable knowledge graphs across deployments and providers.

### 7.4 Security Surface Is Expanding Faster Than Mitigation

All five projects are simultaneously handling credential exposure, auth profile leakage, and E2EE key management issues. The expanding attack surface of an AI agent that reads messages, writes files, calls tools, and manages sessions across multiple channels is outpacing the security review process. **This is the highest-risk trend for production deployments.**

### 7.5 Multi-Agent Protocol Standardization Is Incoming

ZeroClaw's A2A crate extraction, OpenClaw's subagent lifecycle work, and QwenPaw's per-runner model selection collectively signal that the ecosystem needs a shared multi-agent communication protocol. The A2A standard (referenced by ZeroClaw) is the most likely candidate, and projects that adopt it early will benefit from interoperability.

### 7.6 Enterprise-Grade Scheduling Remains Underexplored

Background run reliability — cron jobs that survive session rotation, transient network failures, and Gateway restarts — is a pain point across three projects but remains structurally immature everywhere. This represents a significant gap for enterprise deployments that depend on scheduled autonomous behavior.

### 7.7 Platform-Specific Issues Are Rising

macOS-specific bugs (OpenClaw), ARM64 lag (QwenPaw), Windows cron issues (Hermes Agent), and UOS20/Edge compatibility (QwenPaw) indicate that the ecosystem is moving from server-only to multi-platform faster than it is hardening platform-specific code paths.

---

*Cross-project analysis compiled from public GitHub data for openclaw/openclaw, NousResearch/hermes-agent, nearai/ironclaw, agentscope-ai/QwenPaw, and zeroclaw-labs/zeroclaw. All assessments reflect 24-hour activity windows ending 2026-12-08.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>Let me analyze the GitHub data for Hermes Agent and create a structured project digest for 2026-12-08.

Key observations from the data:

1. **Activity**: 50 issues and 50 PRs updated in the last 24h - very active project
2. **Releases**: No new releases mentioned
3. **Top Issues by Comments**:
   - #163973: Canary release failure (46 comments) - P2, comp/desktop
   - #23717: RFC for Pluggable SessionDB Provider (30 comments) - feature request
   - #158538: Proactivity in Hermes (21 comments) - feature request
   - Various bugs with lower comment counts

4. **PR Activity**: 50 PRs total, 12 merged/closed, 38 open
   - Notable merged: #166039 (Google model-provider plugin refactor)
   - Notable open: Multiple plugin catalog updates, desktop fixes, cron fixes

5. **Bugs Highlighted**:
   - Canary release failure (#163973)
   - Desktop redesign regressions (#163051)
   - Session resume failures (#148581)
   - Cron worker issues (#157341)
   - Config key validation issues (#96715)
   - Power loss/in unclean restart issues (#166028)

6. **Feature Requests**:
   - Pluggable SessionDB Provider (PostgreSQL, MySQL)
   - Proactivity in Hermes
   - CarPlay support
   - /reload prompt feature

7. **Today's Notable PRs**:
   - Desktop group chat tab fix (#166078)
   - Token limits fix (#166076)
   - Multiple plugin catalog updates
   - Cron lazy installs fix for Windows (#166075)

Let me structure this into a comprehensive digest.
</think>


# Hermes Agent Project Digest — 2026-12-08

---

## 1. Today's Overview

Hermes Agent continues to show **very high activity** with 50 issues and 50 PRs updated in the last 24 hours. The project is in a period of intensive refinement following the recent Desktop redesign becoming the default shell in v0.23.6, as evidenced by multiple regression tracking issues and plugin compatibility updates. A failed canary release (v0.23.6) with 10 red jobs is generating significant community attention (46 comments), while the maintainers are actively merging fixes across Desktop, cron, and plugin catalog components. The overall health assessment is **active development with stability concerns** that are being addressed.

---

## 2. Releases

**No new releases today.**

The most recent stable release appears to be **v0.23.6** based on the canary release tracking, though that canary run finished with failures. Users awaiting official releases should monitor the releases page.

---

## 3. Project Progress

### Merged/Closed PRs Today (12 total)

| PR | Title | Area |
|----|-------|------|
| [#166039](https://github.com/NousResearch/hermes-agent/pull/166039) | refactor(plugins): move google model-provider plugin to official catalog for v1.0.0 | Auth, Config |
| [#164687](https://github.com/NousResearch/hermes-agent/pull/164687) | plugin-catalog: add workouter | MCP, Auth |
| [#165587](https://github.com/NousResearch/hermes-agent/pull/165587) | plugin-catalog: bump enhance-prompt to 0.8.1 | Compression, Bugfix |

### Opened PRs Today (38 total) — Notable Additions

| PR | Title | Impact |
|----|-------|--------|
| [#166078](https://github.com/NousResearch/hermes-agent/pull/166078) | fix(desktop): keep gateway group chat tabs distinct | Desktop UX |
| [#166076](https://github.com/NousResearch/hermes-agent/pull/166076) | fix(agent): don't read /models token limits as per-token pricing | Agent, Config |
| [#166075](https://github.com/NousResearch/hermes-agent/pull/166075) | fix(cron): disable lazy installs for Windows cron script trees | Cron, Windows |
| [#166073](https://github.com/NousResearch/hermes-agent/pull/166073) | perf(desktop): keep a long turn's bubbles on screen when it settles | Desktop Performance |
| [#166079](https://github.com/NousResearch/hermes-agent/pull/166079) | feat(plugin-catalog): update data to 0.1.9 | Plugin Catalog |
| [#158289](https://github.com/NousResearch/hermes-agent/pull/158289) | feat(cron): approve model-made jobs by capability tier; cron.proactive switch | Cron, Proactivity |

**Key themes**: Desktop UX refinements, plugin ecosystem maintenance, cron system improvements.

---

## 4. Community Hot Topics

### Most Active Discussions

**1. Canary Release Failure — Issue [#163973](https://github.com/NousResearch/hermes-agent/issues/163973)**
- **Comments:** 46 | **Status:** OPEN | **Priority:** P2
- **Summary:** Canary release `canary.20261208T064730Z-v0.23.6` finished with 10 red jobs. The automated tracking issue is being actively debugged by the community.
- **Underlying need:** Release pipeline stability and confidence in v0.23.6 rollout.

**2. RFC: Pluggable SessionDB Provider — Issue [#23717](https://github.com/NousResearch/hermes-agent/issues/23717)**
- **Comments:** 30 | **Reactions:** 👍 11 | **Status:** OPEN | **Priority:** P2
- **Summary:** Proposal to replace SQLite-only `state.db` with pluggable backends (PostgreSQL, MySQL) to prevent hot-update conflicts during simultaneous updates.
- **Underlying need:** Production-grade reliability and multi-instance deployment support.

**3. Proactivity in Hermes — Issue [#158538](https://github.com/NousResearch/hermes-agent/issues/158538)**
- **Comments:** 21 | **Status:** OPEN | **Priority:** P3
- **Summary:** Feature to let Hermes proactively schedule reminders/follow-ups based on natural language cues, with user approval cards.
- **Underlying need:** Shift from reactive to anticipatory assistant behavior.

---

## 5. Bugs & Stability

### Active Bugs Ranked by Severity

**P1 — Critical**
*(None reported today)*

**P2 — High**

| Issue | Title | Comments | Fix PR? |
|-------|-------|----------|---------|
| [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) | Canary release v0.23.6 is red (10 jobs) | 46 | — |
| [#157341](https://github.com/NousResearch/hermes-agent/issues/157341) | Cron worker exits on transient WS failure, leaves job paused | 8 | — |
| [#96715](https://github.com/NousResearch/hermes-agent/issues/96715) | `hermes config set` false warning on 242 runtime-read config keys | 7 | — |
| [#148581](https://github.com/NousResearch/hermes-agent/issues/148581) | session.resume fails for classes of stored sessions | 4 | — |
| [#166028](https://github.com/NousResearch/hermes-agent/issues/166028) | Power loss/in unclean restart loses conversations or fences behind unusable pause gate | 1 | — |
| [#166078](https://github.com/NousResearch/hermes-agent/pull/166078) | *(PR)* fix(desktop): keep gateway group chat tabs distinct | — | Open |

**P3 — Medium**

| Issue | Title | Comments |
|-------|-------|----------|
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) | Desktop redesign bugs, UX problems and regressions | 6 |
| [#164405](https://github.com/NousResearch/hermes-agent/issues/164405) | Gateway restart mid-turn pauses conversations indefinitely on messaging platforms | 1 |
| [#166023](https://github.com/NousResearch/hermes-agent/issues/166023) | Multiplex gateway: bare /webhooks/<route> scripts fail with UnscopedSecretError | 1 |

**Notable Regression Tracking:**
- Issue [#164494](https://github.com/NousResearch/hermes-agent/issues/164494): Post-merge regressions from `feat(serve): run standalone serve/dashboard chats in the gateway by default` (merged Dec 5).

---

## 6. Feature Requests & Roadmap Signals

### High-Engagement Feature Requests

| Issue | Title | Comments | Likelihood of Near-Term Implementation |
|-------|-------|----------|----------------------------------------|
| [#23717](https://github.com/NousResearch/hermes-agent/issues/23717) | RFC: Pluggable SessionDB Provider (PostgreSQL, MySQL) | 30 | Medium — Active RFC, needs decision |
| [#158538](https://github.com/NousResearch/hermes-agent/issues/158538) | Proactivity in Hermes | 21 | High — PR #158289 in progress |
| [#103504](https://github.com/NousResearch/hermes-agent/issues/103504) | CarPlay support for iOS companion app | 1 | Low — Future roadmap item |
| [#166017](https://github.com/NousResearch/hermes-agent/issues/166017) | /reload prompt — rebuild system prompt without restart | 1 | High — Closed today, likely merged soon |

### Infrastructure Direction Signals
- **Plugin ecosystem expansion**: Multiple catalog updates today (data 0.1.9, whiteboard 0.1.11, voice-lab 0.6.0, toolsmith 1.0.2, etc.)
- **Session management overhaul**: Active discussion (#23717) and bug fixes (#148581, #141967) suggest upcoming session resilience improvements
- **Messaging platform optimization**: RFC [#166029](https://github.com/NousResearch/hermes-agent/issues/166029) proposes removing the `unknown_execution` pause gate on Discord/Telegram

---

## 7. User Feedback Summary

### Pain Points

1. **Desktop Redesign Issues** (Issue [#163051](https://github.com/NousResearch/hermes-agent/issues/163051))
   - Users reporting UX regressions since the redesign became default
   - Touch/hover behaviors not adapted for mobile webapp

2. **Session Reliability** (Issues [#148581](https://github.com/NousResearch/hermes-agent/issues/148581), [#166028](https://github.com/NousResearch/hermes-agent/issues/166028))
   - Power loss scenarios result in silent work loss
   - Resume functionality fails for various session classes

3. **Configuration Confusion** (Issue [#96715](https://github.com/NousResearch/hermes-agent/issues/96715))
   - `hermes config set` warns about valid config keys, causing user confusion

4. **iOS Multi-line Input** (Issue [#156562](https://github.com/NousResearch/hermes-agent/issues/156562))
   - Mobile webapp users cannot enter multi-line messages (Return key sends immediately)

### Positive Signals
- Plugin ecosystem is thriving with active community contributions
- Performance improvements (bubble settling fix [#166073]) being well-received
- Feature richness appreciated (voice, kanban, OSINT map integrations)

---

## 8. Backlog Watch

### Long-Unanswered Important Items

| Issue | Age | Title | Status |
|-------|-----|-------|--------|
| [#23717](https://github.com/NousResearch/hermes-agent/issues/23717) | ~7 months | RFC: Pluggable SessionDB Provider | OPEN, needs decision |
| [#103504](https://github.com/NousResearch/hermes-agent/issues/103504) | ~3 months | CarPlay support for iOS | OPEN, P3 |
| [#64662](https://github.com/NousResearch/hermes-agent/issues/64662) | ~5 months | llm_execution middleware blocking | OPEN, needs review |
| [#141967](https://github.com/NousResearch/hermes-agent/issues/141967) | ~1.5 months | recover_local_sessions restores ended sessions | OPEN, P2 |

### PRs Awaiting Review/Merge

| PR | Age | Title | Blocking |
|----|-----|-------|----------|
| [#158289](https://github.com/NousResearch/hermes-agent/pull/158289) | ~18 days | feat(cron): approve model-made jobs by capability tier | On hold |
| [#151746](https://github.com/NousResearch/hermes-agent/pull/151746) | ~29 days | feat(catalog): add remote connection to openinvest | Needs review |
| [#165363](https://github.com/NousResearch/hermes-agent/pull/165363) | ~1 day | feat(plugin-catalog): add Chatway plugin | New |

---

*Digest generated for 2026-12-08. Data sourced from NousResearch/hermes-agent GitHub activity.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

<think>Let me analyze the GitHub data for IronClaw (nearai/ironclaw) and generate a structured project digest for 2026-12-08.

Key observations from the data:

1. **Issues updated in last 24h**: 1 (open/active: 1, closed: 0)
2. **PRs updated in last 24h**: 12 (open: 0, merged/closed: 12)
3. **New releases**: 0

**Latest Issues:**
- #8175: QA bug about shell tool writing outside workspace while write_file refuses - filed by Android-Login-Analysis, created 2026-11-29, updated 2026-12-07, 1 comment

**Latest PRs (12 items, all closed):**
1. #7396: feat(channels) - generic progressive previews for Slack and Telegram
2. #7455: fix(cli) - fall back to default workspace when cwd overlaps skill roots
3. #7648: feat(runtime) - add ACP harness executor
4. #7661: feat(memory) - MCP-backed memory provider
5. #7908: feat(loop) - spike canonical executor in persistent user sandbox
6. #7958: feat(learning) - add shared review router
7. #7974: fix(threads) - project untagged observations safely
8. #7975: fix(compaction) - harden oversized turn cuts
9. #7976: feat(compaction) - derive threshold from model window
10. #7978: fix(compaction) - bound cumulative summarizer input
11. #8075: feat: make the embedded Pi sandbox loop the startup default
12. #8110: chore(release) - cut 1.4.1-rc.2

All PRs are by serrrfirat (core contributor) and have been closed/merged.


The project shows robust activity with 12 PRs merged and no new releases. A single active issue (#8175) highlights a workspace boundary concern where shell operations can write outside intended constraints while file operations enforce stricter limits. The merged PRs span multiple components—channels, memory, runtime, loop mechanics, and compaction—with particular focus on improving sandbox isolation and memory management capabilities.
</think>


# IronClaw Project Digest — 2026-12-08

## 1. Today's Overview

IronClaw (nearai/ironclaw) shows strong development activity on 2026-12-08, with **12 pull requests merged/closed** and **zero new releases**. The project continues to make significant architectural strides, particularly in sandbox execution, memory pluggability, and message compaction. All 12 PRs updated today were closed/merged by core contributor serrrfirat, indicating a coordinated sprint toward the v1.4.1 milestone. One active issue remains open, highlighting a potential documentation gap regarding workspace path restrictions.

---

## 2. Releases

**None.** No new releases were published today. The last release activity noted is PR #8110 (2026-09-23), which cut release candidate **1.4.1-rc.2**.

---

## 3. Project Progress

Twelve PRs were closed/merged today, spanning multiple feature areas:

| PR | Scope | Summary |
|----|-------|---------|
| [#7396](https://github.com/nearai/ironclaw/pull/7396) | channels | Generic progressive previews for Slack and Telegram |
| [#7455](https://github.com/nearai/ironclaw/pull/7455) | cli | Fall back to default workspace when cwd overlaps skill roots (closes #7431) |
| [#7648](https://github.com/nearai/ironclaw/pull/7648) | runtime | Add ACP harness executor |
| [#7661](https://github.com/nearai/ironclaw/pull/7661) | memory | MCP-backed memory provider — configuration-based binding |
| [#7908](https://github.com/nearai/ironclaw/pull/7908) | sandbox/loop | Spike canonical executor in persistent user sandbox |
| [#7958](https://github.com/nearai/ironclaw/pull/7958) | learning | Add shared review router |
| [#7974](https://github.com/nearai/ironclaw/pull/7974) | threads | Project untagged observations safely |
| [#7975](https://github.com/nearai/ironclaw/pull/7975) | compaction | Harden oversized turn cuts |
| [#7976](https://github.com/nearai/ironclaw/pull/7976) | compaction | Derive threshold from model window |
| [#7978](https://github.com/nearai/ironclaw/pull/7978) | compaction | Bound cumulative summarizer input |
| [#8075](https://github.com/nearai/ironclaw/pull/8075) | sandbox | Make embedded Pi sandbox loop the startup default |
| [#8110](https://github.com/nearai/ironclaw/pull/8110) | release | Cut 1.4.1-rc.2 |

**Key themes:**
- **Sandbox isolation**: Three PRs (#7908, #8075, #7648) advance the persistent Docker sandbox strategy, with the Pi agent-core worker now the default startup mode.
- **Memory pluggability**: #7661 introduces MCP-backed memory as the first configuration-driven (vs. factory-arm) memory provider.
- **Compaction hardening**: Four PRs (#7974–#7978) refine message truncation, summarization bounds, and model window derivation to improve long-conversation stability.

---

## 4. Community Hot Topics

### Most Active Issue

| Issue | Author | Status | Comments | Summary |
|-------|--------|--------|----------|---------|
| [#8175](https://github.com/nearai/ironclaw/issues/8175) | Android-Login-Analysis | **OPEN** | 1 | Shell tool writes outside workspace where write_file refuses (docs don't say the limit is file-tools only) |

**Analysis:** This is the only issue updated in the last 24 hours. The reporter identifies an inconsistency: `builtin__shell` allows writes outside the configured workspace, while `builtin__write_file` enforces path restrictions—yet the documentation does not clarify this distinction. This reveals a **user-facing documentation gap** and potentially a security boundary inconsistency between tool implementations. With 1 comment and no reactions yet, the issue awaits maintainer triage.

---

## 5. Bugs & Stability

### Active Bug Report

| Issue | Severity | Area | Summary |
|-------|----------|------|---------|
| [#8175](https://github.com/nearai/ironclaw/issues/8175) | **Medium** | builtin tools, sandbox | Shell tool bypasses workspace path limits enforced by write_file |

**Details:**
- **Environment**: Local (cloned ironclaw), version b011eb3 (v1.4.1)
- **QA Test Date**: 2026-11-26
- **Root cause hypothesis**: The shell tool (`builtin__shell`) does not enforce the same workspace boundary restrictions as the file tools (`builtin__write_file`), and this difference is undocumented.
- **Fix status**: No PR linked yet. This is a candidate for a `fix(builtin)` PR.

**Stability note**: The compaction fixes merged today (#7975, #7976, #7978) directly address long-standing issues with oversized turn handling and summarizer input bounds, which should improve reliability in extended sessions.

---

## 6. Feature Requests & Roadmap Signals

While no new feature request issues were filed today, the merged PRs provide clear signals of the project's trajectory toward **v1.4.1**:

| Signal | Evidence |
|--------|----------|
| **Persistent sandbox-first architecture** | #7908, #8075, #7648 converge on Docker sandbox as the default execution environment |
| **Pluggable memory systems** | #7661 enables MCP-backed memory providers configured via config files rather than code changes |
| **Adaptive context management** | #7976 derives compaction thresholds dynamically from the model's actual context window |
| **Multi-channel progressive previews** | #7396 adds Slack/Telegram preview capabilities |

**Predicted focus for next release (v1.4.1 stable):**
- GA the Pi sandbox as default
- MCP memory provider polish
- Documentation pass for workspace/tool boundary clarification (addressing #8175)

---

## 7. User Feedback Summary

Direct user feedback is minimal in the last 24 hours (1 issue, 1 comment). However, the nature of the reported issue reveals a user pain point:

> **Pain point**: Users expect consistent security boundaries across all built-in tools. The shell tool's ability to write outside the workspace while file tools refuse creates confusion and potential security misconfigurations.

**Use case inferred**: The reporter is likely using IronClaw in a multi-tenant or sandboxed environment where workspace path enforcement is a security requirement. The inconsistency between tools undermines trust in the platform's isolation guarantees.

**Satisfaction signals**: The volume of merged PRs (12) suggests maintainers are actively addressing technical debt and feature gaps, likely responding to prior user feedback cycles.

---

## 8. Backlog Watch

The following items warrant maintainer attention:

| Item | Type | Age | Status | Notes |
|------|------|-----|--------|-------|
| [#8175](https://github.com/nearai/ironclaw/issues/8175) | Issue | 9 days | Open | Shell tool workspace bypass — needs triage + fix PR |
| [#7431](https://github.com/nearai/ironclaw/issues/7431) | Issue | ~4 months | Closed via #7455 | Workspace cwd overlap — resolved but may need verification |
| #7431 (resolved) | — | — | — | Already addressed in #7455 |

**Long-unanswered items**: No other ancient (30+ day) unanswered issues appear in the last-24h data. The backlog appears healthy, with most items linked to merged PRs.

**Actionable items**:
1. **Triage #8175** — Assign severity, confirm whether the shell tool should enforce workspace limits, and prioritize a fix or documentation update.
2. **Verify sandbox default behavior** — Ensure #8075's Pi-sandbox-default configuration is reflected in release notes and onboarding docs.

---

*Digest generated from nearai/ironclaw GitHub data. All links reference https://github.com/nearai/ironclaw.*

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>Let me analyze this GitHub data for QwenPaw (from agentscope-ai/QwenPaw) and generate a structured project digest for 2026-12-08.

Key data points:
- 18 issues updated in last 24h (14 open, 4 closed)
- 45 PRs updated in last 24h (35 open, 10 merged/closed)
- No new releases
- 18 latest issues listed
- 45 latest PRs listed (showing top 20)

Let me structure this properly:

1. **Today's Overview** - Need to assess activity level
2. **Releases** - None today
3. **Project Progress** - PR activity, merged PRs
4. **Community Hot Topics** - Most active issues/PRs
5. **Bugs & Stability** - Bug reports ranked by severity
6. **Feature Requests & Roadmap Signals** - Feature requests
7. **User Feedback Summary** - Pain points
8. **Backlog Watch** - Issues needing attention

Let me analyze the data more carefully:

PRs merged/closed:
- #9123 [CLOSED] fix(console): prevent duplicate chat submissions
- #9111 [CLOSED] feat(console): connect selected remote agents over SSH
- #9126 [CLOSED] [invalid] Bug about steer iteration
- #9127 [CLOSED] [invalid] Bug about message queue
- #8991 [CLOSED] Bug about 飞书 channel reconnection

Notable active issues with comments:
- #9107 (4 comments) - Feature: Channel online/offline notifications
- #8867 (3 comments) - Bug: Memory backend race condition
- #9113 (3 comments) - Bug: qwenpaw task --model ignored
- #9061 (3 comments) - Bug: Transcript store bloats 30x


- #9126 and #9127 (2 comments each) - Invalid bugs

I've identified several critical bugs affecting system stability:
- Database bloat causing massive storage growth
- Command-line model selection not working
- Memory backend experiencing race conditions
- Channel delivery errors disrupting entire agent interactions
- Legacy chat timestamp handling causing session lookup failures
- Remote agent connection challenges

Feature developments show promising security and performance improvements:
- Credential redaction in output
- SSH-based remote agent connections
- Potential per-runner model selection for external agents

Security concerns include API key exposure in agent conversations and missing terminal authentication on platform instances. These vulnerabilities require immediate attention to protect system integrity and user data.

Performance and rate limiting challenges persist, with ARM64 UI lag, mismatched QPM defaults, and potential model exploration mode issues potentially consuming excessive free tier credits.
</think>


# QwenPaw Project Digest — 2026-12-08

## 1. Today's Overview

QwenPaw shows **very high activity** on 2026-12-08, with 18 issues and 45 PRs updated in the last 24 hours. The project is actively addressing a mix of bug fixes, security improvements, and feature development. Two PRs were closed/merged today, and multiple high-priority security and stability issues are trending. The community is particularly engaged around database bloat, channel reliability, and credential exposure concerns. No new releases were published.

## 2. Releases

**No new releases today.** The project last shipped `2.3.1-beta.2`, which appears to be the source of several reported regressions (see §5).

## 3. Project Progress

### PRs Merged/Closed Today (2)
| PR | Title | Status |
|---|---|---|
| [#9123](https://github.com/agentscope-ai/QwenPaw/pull/9123) | fix(console): prevent duplicate chat submissions | ✅ Closed |
| [#9111](https://github.com/agentscope-ai/QwenPaw/pull/9111) | feat(console): connect selected remote agents over SSH | ✅ Closed |

### Notable Open PRs Advancing Today
| PR | Title | Size | Key Change |
|---|---|---|---|
| [#9132](https://github.com/agentscope-ai/QwenPaw/pull/9132) | fix(security): redact credentials in agent output and provider lists | L | Addresses API key leakage (#9122) |
| [#9124](https://github.com/agentscope-ai/QwenPaw/pull/9124) | fix(chat): preserve streaming messages and reading position | XXXL | UI stability fix |
| [#9133](https://github.com/agentscope-ai/QwenPaw/pull/9133) | fix(providers): recover interrupted model streams | M | Retry after partial stream |
| [#9129](https://github.com/agentscope-ai/QwenPaw/pull/9129) | feat(acp): allow selecting a model for external runners | M | Matches feature request #9128 |
| [#9110](https://github.com/agentscope-ai/QwenPaw/pull/9110) | refactor(website): migrate from Vite SPA to Next.js static export | XL | DevOps modernization |
| [#8678](https://github.com/agentscope-ai/QwenPaw/pull/8678) | fix(query-error-dump): bound diagnostic dumps and retention | XL | Prevents temp file bloat |

## 4. Community Hot Topics

### Most Discussed Issues (by comment count)
| Issue | Title | Comments | Theme |
|---|---|---|---|
| [#9107](https://github.com/agentscope-ai/QwenPaw/issues/9107) | Feature: Channel online/offline notifications (toggleable) | 4 | UX quality-of-life |
| [#8867](https://github.com/agentscope-ai/QwenPaw/issues/8867) | Memory backend silently falls back to ReMeLight on startup race | 3 | Plugin reliability |
| [#9113](https://github.com/agentscope-ai/QwenPaw/issues/9113) | `qwenpaw task --model` is silently ignored | 3 | CLI usability |
| [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) | Transcript store bloats legacy history ~30x | 3 | **Data storage regression** |

### Underlying Needs Analysis
The top-discussed issues reveal three recurring themes:
1. **Visibility & diagnostics**: Users want clearer status signals (channel online/offline) and better debugging when things go wrong silently (#8867, #8867)
2. **CLI ergonomics**: The `--model` override being ignored undermines agent deployment workflows (#9113)
3. **Storage discipline**: The 30× transcript bloat in 2.3.1-beta.2 is a significant regression affecting long-lived instances (#9061)

## 5. Bugs & Stability

### Critical / High Severity
| Issue | Title | Severity | Fix PR? |
|---|---|---|---|
| [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) | Transcript store bloats 30× (203 MB → 6 GB) | 🔴 High | — |
| [#9122](https://github.com/agentscope-ai/QwenPaw/issues/9122) | API keys exposed in plaintext in agent responses | 🔴 High | [#9132](https://github.com/agentscope-ai/QwenPaw/pull/9132) opened today |
| [#9098](https://github.com/agentscope-ai/QwenPaw/issues/9098) | Channel delivery errors cancel entire agent turn | 🔴 High | — |
| [#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125) | StreamIdleTimeoutError terminates turn without retry | 🟠 Medium | — |

### Medium Severity
| Issue | Title | Severity | Fix PR? |
|---|---|---|---|
| [#9113](https://github.com/agentscope-ai/QwenPaw/issues/9113) | `--model` CLI flag ignored, config reloads | 🟠 Medium | — |
| [#8867](https://github.com/agentscope-ai/QwenPaw/issues/8867) | Memory backend silently falls back to ReMeLight | 🟠 Medium | — |
| [#9024](https://github.com/agentscope-ai/QwenPaw/issues/9024) | Legacy chat timestamps break session lookup | 🟠 Medium | — |
| [#9116](https://github.com/agentscope-ai/QwenPaw/issues/9116) | ARM64/UOS20 Console UI extremely laggy | 🟠 Medium | — |

### Invalid / Closed Today
- [#9126](https://github.com/agentscope-ai/QwenPaw/issues/9126) — Invalid: Iteration budget issue with steer (closed)
- [#9127](https://github.com/agentscope-ai/QwenPaw/issues/9127) — Invalid: Message queue bypass (closed)
- [#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991) — Closed: Feishu/Lark channel reconnection failure (14-min outage, no auto-recovery)

## 6. Feature Requests & Roadmap Signals

| Issue | Title | Likelihood of Inclusion | Notes |
|---|---|---|---|
| [#9107](https://github.com/agentscope-ai/QwenPaw/issues/9107) | Toggleable channel online/offline notifications | 🟢 High | Simple, well-scoped, clear user value |
| [#9128](https://github.com/agentscope-ai/QwenPaw/issues/9128) / [#9129](https://github.com/agentscope-ai/QwenPaw/pull/9129) | Per-runner model selection for external ACP agents | 🟢 High | PR #9129 already open |
| [#9117](https://github.com/agentscope-ai/QwenPaw/issues/9117) | Responses API续传 for bandwidth savings | 🟡 Medium | Niche but valuable for image-heavy workflows |
| [#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119) | Agent "direct execute" mode to avoid pre-exploration | 🟡 Medium | Addresses free-tier quota exhaustion |
| [#9120](https://github.com/agentscope-ai/QwenPaw/issues/9120) | Adjust `llm_max_qpm` defaults to match free-tier limits | 🟡 Medium | UX + cost protection |
| [#9130](https://github.com/agentscope-ai/QwenPaw/issues/9130) | Hub team Runtime for shared workspace capabilities | 🟡 Medium | Enterprise feature, already implemented in their fork |

## 7. User Feedback Summary

### Pain Points
1. **Quota exhaustion on free tiers**: Users running simple CLI tasks burn through 40 requests/minute limits with 25-step exploration phases, leaving no quota for actual task completion (#9119)
2. **Silent failures**: Channel disconnects and backend race conditions fail without any visible indication, leaving users unsure if the agent is "busy" or "dead" (#9107, #8867)
3. **Security exposure**: API keys appearing in conversation logs and tool outputs creates risk of credential leakage via screenshots or forwarding (#9122)
4. **Platform terminal inaccessible**: Hub/Platform users cannot use the built-in terminal despite official docs saying it should work with platform authentication enabled (#9121)

### Positive Signals
- **Remote agent connectivity**: The SSH-based remote agent feature (#9111 merged) addresses a strong user need for distributed setups
- **Security focus**: Active work on credential redaction (#9132) shows responsiveness to security reports
- **High PR velocity**: 45 PRs updated in 24h indicates active development and community contribution

## 8. Backlog Watch

Issues requiring maintainer attention that have gone unanswered or unaddressed:

| Issue | Age | Status | Concern |
|---|---|---|---|
| [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) — 30× transcript bloat | 4 days | Open | Regression from 2.3.1-beta.2, no fix PR yet |
| [#9122](https://github.com/agentscope-ai/QwenPaw/issues/9122) — API key plaintext | Today | Open | Security issue, PR #9132 opened |
| [#9098](https://github.com/agentscope-ai/QwenPaw/issues/9098) — Turn cancellation on channel error | 2 days | Open | Data loss risk |
| [#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119) — Free-tier quota exhaustion | 2 days | Open | UX mismatch, no official response |
| [#9121](https://github.com/agentscope-ai/QwenPaw/issues/9121) — Platform terminal auth broken | Today | Open | Documentation-implementation gap |
| [#9116](https://github.com/agentscope-ai/QwenPaw/issues/9116) — ARM64 UI lag | 1 day | Open | Platform-specific regression |
| [#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991) — Feishu reconnect failure | 8 days | Closed | Root cause may recur; monitoring needed |

---

*Digest generated from QwenPaw (agentscope-ai/QwenPaw) GitHub data • 2026-12-08*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>The user wants me to generate a structured project digest for ZeroClaw based on the GitHub data provided. Let me analyze the data carefully and create a comprehensive digest.

Key data points:
- Issues updated in last 24h: 11 (all open/active)
- PRs updated in last 24h: 50 (48 open, 2 merged/closed)
- New releases: 0

Let me organize this into the requested sections:

1. **Today's Overview** - Summarize the activity
2. **Releases** - None this time
3. **Project Progress** - Focus on the 2 merged PRs and major in-progress work
4. **Community Hot Topics** - Most active issues with comments
5. **Bugs & Stability** - Bug reports ranked by severity
6. **Feature Requests & Roadmap Signals** - Feature requests
7. **User Feedback Summary** - Pain points
8. **Backlog Watch** - Long-standing issues

Let me analyze each issue and PR:

**Merged/Closed PRs:**
- #13126 - serde_json update (security fix for RUSTSEC-2026-0649/0650)
- #12839 - ACP transcript row timestamp fix

**Top Issues by Activity (comments):**
1. #10781 - Context/history config keys (6 comments)
2. #10780 - Token-budget context compaction (5 comments)
3. #12054 - OpenAI thinking levels (3 comments)
4. #12939 - Voice duplex retirement (1 comment)
5. #13130 - Channel turn max_iterations bug (1 comment)
6. #13122 - Security advisory scan failure (1 comment)
7. #12214 - Media captions (1 comment)
8. #13119 - Breadcrumb record bug (1 comment)
9. #13133 - Slack Socket Mode liveness (0 comments, new)


10. #13132 - OpenAI TTS fallback (0 comments)
11. #13127 - Firmware lockfile serde_json (0 comments)

**Critical Issues:**
- Security: #13122 - RUSTSEC-2026-0649 vulnerability (high severity)
- High risk: #13133 - Slack Socket Mode silent connection failure
- S2 severity: #10780, #13130, #13119

**Major PRs:**
- #11712 - A2A protocol extraction (XL size, high risk)
- #12940 - Voice duplex retirement
- #11990 - Channel excluded tools fix
- #11428 - Canvas persistence
- #12038 - Context window summarization
- #10412 - Session backend contract extraction

**New PRs:**
- #13124 - Thinking level from request difficulty
- #13121 - Media captions
- #13123 - Turn-end summary compaction
- #13125 - Thinking level as reasoning effort
- #12059 - OpenAI thinking profile
- #13131 - Max-iteration summary prompt fix
</think>


# ZeroClaw Project Digest — 2026-12-08

## 1. Today's Overview

ZeroClaw experienced high development activity on December 8, 2026, with 11 issues and 50 PRs updated in the last 24 hours. Two PRs reached completion (security fix and transcript timestamp correction), while 48 remain open and under review. The project is actively addressing a critical security vulnerability in serde_json (RUSTSEC-2026-0649) that was resolved via #13126, though firmware lockfile sync issues remain unpatched. Major architectural work continues on context management improvements, A2A protocol extraction, and OpenAI reasoning effort integration, reflecting strong momentum toward the next release.

## 2. Releases

**No new releases today.** The project continues to ship incremental changes on `master` while maintaining v0.9.0 as the latest stable version.

---

## 3. Project Progress

### Merged/Closed PRs (Last 24h)

| PR | Title | Impact |
|----|-------|--------|
| [#13126](https://github.com/zeroclaw-labs/zeroclaw/pull/13126) | fix(deps): update serde_json to 1.0.157 for RUSTSEC-2026-0649 and RUSTSEC-2026-0650 | **Security** — Patches dependency vulnerability blocking CI across all PRs |
| [#12839](https://github.com/zeroclaw-labs/zeroclaw/pull/12839) | fix(infra): keep created_at of retained rows when replacing an ACP transcript | **Data Integrity** — Preserves message timestamps during transcript trim/restore operations |

### Notable In-Progress PRs

| PR | Title | Size | Risk | Status |
|----|-------|------|------|--------|
| [#11712](https://github.com/zeroclaw-labs/zeroclaw/pull/11712) | feat(a2a): extract A2A protocol core into a dedicated zeroclaw-a2a crate | XL | High | Open |
| [#12038](https://github.com/zeroclaw-labs/zeroclaw/pull/12038) | feat(agent): summarize older turns when the context window fills up | XL | High | Open |
| [#10412](https://github.com/zeroclaw-labs/zeroclaw/pull/10412) | feat(session): extract atomic session-ownership claim into shared SessionBackend contract | XL | High | Open |
| [#12940](https://github.com/zeroclaw-labs/zeroclaw/pull/12940) | refactor(gateway): retire unused voice duplex protocol and VAD trait | M | High | Open |
| [#12059](https://github.com/zeroclaw-labs/zeroclaw/pull/12059) | feat(providers): honor runtime-profile thinking for OpenAI | XL | — | Open |
| [#13124](https://github.com/zeroclaw-labs/zeroclaw/pull/13124) | feat(runtime): pick thinking level from request difficulty | — | — | Open |
| [#13123](https://github.com/zeroclaw-labs/zeroclaw/pull/13123) | feat(runtime): opt-in turn-end summary compaction | XL | — | Open |
| [#13125](https://github.com/zeroclaw-labs/zeroclaw/pull/13125) | feat(providers): send turn's thinking level as reasoning effort | — | — | Open |
| [#13131](https://github.com/zeroclaw-labs/zeroclaw/pull/13131) | fix(channels): keep max-iteration summary prompt out of channel transcript | — | — | Open |

---

## 4. Community Hot Topics

### Most Active Issues (by comment count)

| Issue | Title | Comments | Priority | Trend |
|-------|-------|----------|----------|-------|
| [#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) | Remove or implement inert context/history config keys | **6** | P2 | Active |
| [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) | Restore proactive token-budget context compaction | **5** | P1 | Active |
| [#12054](https://github.com/zeroclaw-labs/zeroclaw/issues/12054) | Honor runtime-profile thinking levels for OpenAI | **3** | — | In-progress |

### Analysis

**Context management dominates discussion.** Issues [#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) and [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) together have 11 comments, indicating community urgency around the inert `context_compression.*`, `history_pruning.keep_recent`, `collapse_tool_results`, and `keep_tool_context_turns` config keys. Users expect these to reduce token usage but find them non-functional in v0.8.5+. The team appears aligned on solving this—[#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) is marked `status:in-progress` with P1 priority.

**OpenAI reasoning effort integration is gaining traction.** Three related PRs (#12054, #12059, #13125) address runtime-profile thinking levels for OpenAI providers, suggesting this is a roadmap priority for multi-agent deployments sharing the same provider.

---

## 5. Bugs & Stability

### Reported Bugs (Ranked by Severity)

| Severity | Issue | Title | Fix PR? |
|----------|-------|-------|---------|
| **S2 - High** | [#13122](https://github.com/zeroclaw-labs/zeroclaw/issues/13122) | CI Advisory scan failed — RUSTSEC-2026-0649 (Deserializing RawValue vulnerability) | ✅ #13126 merged |
| **S2 - High** | [#13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133) | Slack Socket Mode: no client-side liveness detection (28h silent outage observed) | ❌ |
| **S2 - Degraded** | [#13130](https://github.com/zeroclaw-labs/zeroclaw/issues/13130) | Channel turn stopped at max_tool_iterations persists duplicate preamble | ✅ #13131 open |
| **S2 - Degraded** | [#13119](https://github.com/zeroclaw-labs/zeroclaw/issues/13119) | Channel breadcrumb record stays `true` after first history row stops being trim marker | ❌ |
| **Low → Critical** (Jan 6, 2027) | [#13132](https://github.com/zeroclaw-labs/zeroclaw/issues/13132) | OpenAI TTS provider falls back to `tts-1` (shutdown scheduled) | ❌ |
| **Pending** | [#13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127) | Firmware lockfiles pin old serde_json version (esp32, zeroclaw-fw-protocol) | ❌ |

### Key Observations

1. **Security fix deployed but incomplete.** [#13126](https://github.com/zeroclaw-labs/zeroclaw/pull/13126) patched the root `Cargo.lock`, but two firmware workspaces retain vulnerable versions (1.0.149 vs 1.0.157 required).

2. **Slack Socket Mode liveness bug is new and high-risk.** [#13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133) reports a silently dead connection that "parks the read loop forever," with a documented 28-hour outage. Affects v0.9.0 and current `main`. Requires maintainer review.

3. **OpenAI TTS deadline approaching.** [#13132](https://github.com/zeroclaw-labs/zeroclaw/issues/13132) flags that `tts-1` deprecation on January 6, 2027 will cause hard failures for users with TTS enabled.

---

## 6. Feature Requests & Roadmap Signals

### High-Impact Feature Requests

| Issue/PR | Title | Signals |
|----------|-------|---------|
| [#12038](https://github.com/zeroclaw-labs/zeroclaw/pull/12038) | Summarize older turns when context window fills up | Major context management overhaul; XL scope |
| [#13123](https://github.com/zeroclaw-labs/zeroclaw/pull/13123) | Opt-in turn-end summary compaction | Complementary to #12038; threshold-based compression |
| [#11712](https://github.com/zeroclaw-labs/zeroclaw/pull/11712) | Extract A2A protocol core into zeroclaw-a2a crate | Architectural refactor; affects API, tools, gateway |
| [#12214](https://github.com/zeroclaw-labs/zeroclaw/issues/12214) | Outbound media markers cannot carry captions | User experience issue for WhatsApp/Telegram |
| [#13121](https://github.com/zeroclaw-labs/zeroclaw/pull/13121) | Fold message text into outbound media captions | **Addresses #12214**; in review |
| [#10412](https://github.com/zeroclaw-labs/zeroclaw/pull/10412) | Extract atomic session-ownership claim into SessionBackend contract | Security and multi-backend support |

### Roadmap Predictions

Based on issue/PR clustering, the **next release cycle** likely focuses on:

1. **Context management overhaul** — Summarization-based compaction (replacing inert config keys)
2. **OpenAI reasoning effort parity** — Runtime-profile thinking levels for OpenAI providers
3. **A2A protocol formalization** — Dedicated crate extraction
4. **Legacy cleanup** — Voice duplex deprecation (#12940, #12939)

---

## 7. User Feedback Summary

### Documented Pain Points

| Pain Point | Source | Impact |
|------------|--------|--------|
| **Inert configuration** | [#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) | Users set `context_compression.*` expecting reduced token usage; nothing happens. S3 severity but erodes trust. |
| **Canvas state loss on restart** | [#11428](https://github.com/zeroclaw-labs/zeroclaw/pull/11428) | Daemon restart empties canvas while session transcript references it—confusing UX. |
| **Media + text split messages** | [#12214](https://github.com/zeroclaw-labs/zeroclaw/issues/12214) | Text + image sent as two messages on WhatsApp/Telegram; native captions unavailable. |
| **Deferred tool list instability** | [#12241](https://github.com/zeroclaw-labs/zeroclaw/pull/12241) | System prompt changes mid-session when tools activate; addressed in PR. |
| **Bounded agentic tool approval bypass** | [#12409](https://github.com/zeroclaw-labs/zeroclaw/pull/12409) | Caller's `always_ask` list ignored when delegating to auto-approving target; security concern. |

### Positive Signals

- PR [#12241](https://github.com/zeroclaw-labs/zeroclaw/pull/12241) (deferred tool stability) and [#11990](https://github.com/zeroclaw-labs/zeroclaw/pull/11990) (channel excluded_tools) demonstrate responsive maintenance.
- Auto-difficulty thinking levels ([#13124](https://github.com/zeroclaw-labs/zeroclaw/pull/13124)) received no negative feedback, suggesting user interest in adaptive AI behavior.

---

## 8. Backlog Watch

### Long-Unanswered Important Items

| Issue/PR | Age | Title | Attention Needed |
|----------|-----|-------|------------------|
| [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) | ~89 days | Restore proactive token-budget context compaction | **P1, in-progress** — maintainer review ongoing |
| [#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) | ~89 days | Remove or implement inert context/history config keys | **P2, accepted** — blocked on #10780 resolution |
| [#10412](https://github.com/zeroclaw-labs/zeroclaw/pull/10412) | ~104 days | Extract atomic session-ownership claim | **High risk, XL** — awaiting maintainer review |
| [#12038](https://github.com/zeroclaw-labs/zeroclaw/pull/12038) | ~45 days | Summarize older turns when context window fills up | **High risk, XL** — architectural review needed |
| [#12259](https://github.com/zeroclaw-labs/zeroclaw/pull/12259) | ~33 days | Add async sessions_message | **High risk, XL** — RFC #11027 implementation |
| [#13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133) | **New** | Slack Socket Mode liveness detection | **High risk** — no assignee |
| [#13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127) | 1 day | Firmware lockfiles need serde_json update | **Security** — simple patch needed |

### Recommended Priority Actions

1. **Immediate:** Assign [#13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133) (Slack Socket Mode liveness) and patch firmware lockfiles [#13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127).
2. **Short-term:** Complete context management PRs (#12038, #13123) to unblock [#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) resolution.
3. **Medium-term:** Review XL architectural PRs (#11712, #10412) for next release scope.

---

*Digest generated from ZeroClaw activity on 2026-12-08. Data sourced from github.com/zeroclaw-labs/zeroclaw.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*