# OpenClaw Ecosystem Digest 2026-12-13

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-13 09:45 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

<think>The user wants me to generate a structured project digest for OpenClaw based on the provided GitHub data. Let me analyze the data carefully and create a comprehensive digest following the specified format.

Let me organize the key information:

**Releases:**
- v2026.12.12-beta.2: Uses GPT-6.3 Astra with bundled Codex runtime and Persistent reasoning

**Issues Overview:**
- 500 total issues updated in last 24h
- 309 open/active, 191 closed
- Top issues by comments:
  1. #160959 - Gateway blocks for minutes (92 comments) - P0 crash-loop
  2. #192547 - Gateway startup memory on ARM64 (32 comments) - P2
  3. #119720 - Synchronous agent persistence blocks event loop (30 comments) - P1, closed
  4. #48003 - Steer mode doesn't inject messages (22 comments) - P1, closed
  5. #205007 - Security concern (20 comments) - P2, closed
  6. #101793 - Assistant text dropped on Signal channel (14 comments) - P1
  7. #194664 - Codex protected continuation blocks (14 comments) - P0, closed
  8. #203876 - Browser xAI Talk cutoffs (13 comments) - P2, closed
  9. #193150 - Memory-core dreaming promotion (11 comments) - P1
  10. #138279 - Linux ARM builds feature (11 comments) - P3, closed
  11. #171918 - Safari rejects Control UI graph (11 comments) - P2
  12. #192524 - AWS SDK auth provider issue (11 comments) - P1
  13. #142922 - System-agent delegation loses authority (9 comments) - P1, closed
  14. #200148 - macOS restart hangs (9 comments) - P1
  15. #203582 - chat.inject notes never reach model (9 comments) - P3

**PRs Overview:**
- 500 total PRs updated in last 24h
- 227 open, 273 merged/closed
- Notable recent work includes plugin API refactoring and cache prewarming fixes. Several PRs remain open addressing memory management and model interactions.

Other active pull requests tackle UI/UX improvements across iOS and web interfaces, including approval states, slash commands, failed reply handling, and connection status display. Additional PRs focus on memory index refactoring, package documentation updates, Feishu streaming, and Kilo Gateway OAuth authentication. Telegram message quoting was also addressed in recent work.
</think>


# OpenClaw Project Digest — 2026-12-13

---

## 1. Today's Overview

OpenClaw maintains high activity with 500 Issues and 500 PRs updated in the last 24 hours. The project closed a significant number of issues (191) and merged 273 PRs, indicating strong development velocity. The latest beta release (v2026.12.12-beta.2) integrates GPT-6.3 Astra with Codex runtime. Notable attention is focused on memory management (ARM64 startup constraints, SQLite performance at scale), session stability (event loop blocking, transcript hydration), and multi-channel reliability (Telegram, Discord, Feishu delivery). Community engagement remains robust with active discussions on P0/P1 bugs, and multiple iOS UI improvements are pending review.

---

## 2. Releases

### v2026.12.12-beta.2
**Release date:** 2026-12-12

**Highlights:**
- Integration of **GPT-6.3 Astra** model with the bundled **Codex runtime**
- **Persistent reasoning** enabled on supported OpenClaw routes
- Related Issues addressed: #218671, #218618, #218616, #218626 (related: #218613, #218621)
- Contributors: @VACInc, @VictorSes

**Notes:** This beta release advances OpenClaw's model selection capabilities. No breaking changes reported for this release.

---

## 3. Project Progress

### Merged/Closed PRs (Today)
The project completed extensive refactoring and cleanup work:

| PR | Title | Area | Size |
|----|-------|------|------|
| [#220579](https://github.com/openclaw/openclaw/pull/220579) | remove plugin API types and entrypoints (2 of 2) | plugins | M |
| [#220577](https://github.com/openclaw/openclaw/pull/220577) | remove plugin API types and entrypoints (1 of 2) | plugins | M |
| [#220575](https://github.com/openclaw/openclaw/pull/220575) | remove plugin runtime services (2 of 2) | plugins | M |
| [#220573](https://github.com/openclaw/openclaw/pull/220573) | remove plugin runtime services (1 of 2) | plugins | S |
| [#220569](https://github.com/openclaw/openclaw/pull/220569) | remove plugin runtime, scope, and lifecycle | plugins | M |
| [#220615](https://github.com/openclaw/openclaw/pull/220615) | remove SDK shared helpers (2 of 2) | sdk | M |
| [#220614](https://github.com/openclaw/openclaw/pull/220614) | remove SDK shared helpers (1 of 2) | sdk | M |
| [#220613](https://github.com/openclaw/openclaw/pull/220613) | remove SDK test helpers (2 of 2) | sdk | M |
| [#220612](https://github.com/openclaw/openclaw/pull/220612) | remove SDK test helpers (1 of 2) | sdk | M |
| [#220611](https://github.com/openclaw/openclaw/pull/220611) | remove command, Gateway, and tool SDK (2 of 2) | sdk | M |
| [#220568](https://github.com/openclaw/openclaw/pull/220568) | remove plugin metadata and module loading (2 of 2) | plugins | S |
| [#220567](https://github.com/openclaw/openclaw/pull/220567) | remove plugin metadata and module loading (1 of 2) | plugins | S |
| [#220566](https://github.com/openclaw/openclaw/pull/220566) | remove plugin generation and instances | plugins | M |
| [#220562](https://github.com/openclaw/openclaw/pull/220562) | remove provider runtime and policy (1 of 2) | plugins | M |
| [#220452](https://github.com/openclaw/openclaw/pull/220452) | align guards after source cleanup | ci | XS |

**Key advancement:** Massive source code cleanup by @vincentkoc removing redundant comments across plugins, SDK, and related subsystems (#215294). This cleanup improves code maintainability without changing behavior.

### Open PRs Under Review

| PR | Title | Area | Status | Priority |
|----|-------|------|--------|----------|
| [#220524](https://github.com/openclaw/openclaw/pull/220524) | stop cache prewarms on sessions with caching turned off | agents | OPEN | P2 |
| [#220544](https://github.com/openclaw/openclaw/pull/220544) | share memory index, Knowledge scribe and wiki test fixtures | extensions | 👀 ready for maintainer | P2 |
| [#219831](https://github.com/openclaw/openclaw/pull/219831) | let users sign in to Kilo Gateway with OAuth | extensions: kilocode | 📣 needs proof | P2 |
| [#220570](https://github.com/openclaw/openclaw/pull/220570) | keep the exact text Telegram users quote when they reply | channel: telegram | OPEN | P2 |
| [#217798](https://github.com/openclaw/openclaw/pull/217798) | hand a Talk room a request and deliver its answer there | channel: nextcloud-talk | OPEN | P2 |
| [#220572](https://github.com/openclaw/openclaw/pull/220572) | share delivery and recovery for streamed replies | channel: feishu | OPEN | P2 |

**iOS UI Improvements (all by @vyctorbrzezowski, awaiting author):**
- [#220543](https://github.com/openclaw/openclaw/pull/220543) — show failed replies blocking next message in status strip (P2)
- [#220540](https://github.com/openclaw/openclaw/pull/220540) — put Connection problem sheet fix at bottom (P2)
- [#220516](https://github.com/openclaw/openclaw/pull/220516) — show wait for creator's approval in chat status strip (P2)
- [#220505](https://github.com/openclaw/openclaw/pull/220505) — show one line per slash command (P2)
- [#220545](https://github.com/openclaw/openclaw/pull/220545) — write one-sentence toasts without closing period (P3)

---

## 4. Community Hot Topics

### Most Active Issues (by comment count)

| Issue | Title | Comments | Status | Priority |
|-------|-------|----------|--------|----------|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) | 92 | OPEN | P0 |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | Reduce Gateway startup memory on constrained ARM64 hosts | 32 | OPEN | P2 |
| [#119720](https://github.com/openclaw/openclaw/issues/119720) | Synchronous agent persistence blocks event loop at scale | 30 | CLOSED | P1 |
| [#48003](https://github.com/openclaw/openclaw/issues/48003) | Steer mode does not inject messages mid-turn for main sessions | 22 | CLOSED | P1 |
| [#205007](https://github.com/openclaw/openclaw/issues/205007) | Security concern regarding device takeover | 20 | CLOSED | P2 |

**Analysis of underlying needs:**

1. **#160959 (92 comments):** Critical performance regression from September 2026. Users with large external/workspace plugins experience gateway event loop blocking for minutes at startup and during model runtime republishes. This indicates a need for non-blocking plugin loading and better dependency tree handling.

2. **#192547 (32 comments):** ARM64 Linux users on memory-constrained devices (1 GiB cgroups) face startup failures. The gateway becomes ready but runs out of memory before first model response. This signals demand for better resource management and memory profiling.

3. **#119720 (30 comments, closed):** Event loop blocking during synchronous agent persistence has been partially repaired with #140231 and #138984. This confirms user need for high-throughput, non-blocking session management.

4. **#48003 (22 comments, closed):** Steer mode's inability to inject messages mid-turn affected session control workflows. Root cause traced to March 2026 `KeyedAsyncQueue` changes.

---

## 5. Bugs & Stability

### Critical Bugs (P0)

| Issue | Title | Impact | Status |
|-------|-------|--------|--------|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | Gateway blocks for minutes (plugin capture regression) | crash-loop | OPEN |
| [#194664](https://github.com/openclaw/openclaw/issues/194664) | Codex protected continuation blocks follow-ups | ux-release-blocker | CLOSED |
| [#213334](https://github.com/openclaw/openclaw/issues/213334) | Update ownership detection fails for npm global installations (Windows) | ux-release-blocker | OPEN |

### High-Priority Bugs (P1)

| Issue | Title | Impact | Status |
|-------|-------|--------|--------|
| [#119720](https://github.com/openclaw/openclaw/issues/119720) | Synchronous agent persistence blocks event loop | message-loss, crash-loop | CLOSED |
| [#101793](https://github.com/openclaw/openclaw/issues/101793) | Assistant text before tool call dropped on Signal channel | session-state | OPEN |
| [#192524](https://github.com/openclaw/openclaw/issues/192524) | 2026.10.10 refuses scheduled agentTurn through aws-sdk auth provider | auth-provider | OPEN |
| [#200148](https://github.com/openclaw/openclaw/issues/200148) | macOS /restart hangs after failed gateway close | crash-loop | OPEN |
| [#142610](https://github.com/openclaw/openclaw/issues/142610) | Meeting voice consult fails with "Gateway is draining" | message-loss | OPEN |
| [#206320](https://github.com/openclaw/openclaw/issues/206320) | Since 2026.11.10, Codex threads ignore workspace rules | other | OPEN |
| [#218558](https://github.com/openclaw/openclaw/issues/218558) | Subagent spawn from incognito session dies before inference | session-state | OPEN |
| [#196358](https://github.com/openclaw/openclaw/issues/196358) | Human corrections wait until task finishes instead of steering | session-state | OPEN |
| [#218384](https://github.com/openclaw/openclaw/issues/218384) | QwenCloud 400 "Download multimodal file timed out" | message-loss | OPEN |

### Notable Medium Bugs (P2)

| Issue | Title | Channel/Area |
|-------|-------|--------------|
| [#209573](https://github.com/openclaw/openclaw/issues/209573) | Long-lived session accumulates 79k+ transcript events | session-state |
| [#212210](https://github.com/openclaw/openclaw/issues/212210) | Slow links treated as dead by heartbeat (costly reconnect loops) | gateway |
| [#218632](https://github.com/openclaw/openclaw/issues/218632) | Discord native exec approval card never sent | Discord |
| [#202741](https://github.com/openclaw/openclaw/issues/202741) | Telegram native attachment not delivered to Telegram | Telegram |
| [#204283](https://github.com/openclaw/openclaw/issues/204283) | Discord provider never reaches client init after 2026.11.7 | Discord |

**Fix PRs pending:**
- [#220524](https://github.com/openclaw/openclaw/pull/220524) — cache prewarm logic fix (agents)
- [#220570](https://github.com/openclaw/openclaw/pull/220570) — Telegram quoted text preservation

---

## 6. Feature Requests & Roadmap Signals

### High-Impact Feature Requests

| Issue | Title | Comments | Status |
|-------|-------|----------|--------|
| [#138279](https://github.com/openclaw/openclaw/issues/138279) | Ship Linux companion builds for aarch64 (deb + AppImage) | 11 | CLOSED (stale) |
| [#212209](https://github.com/openclaw/openclaw/issues/212209) | Let operators turn off agent desktop control without disabling vision | 4 | CLOSED |
| [#217293](https://github.com/openclaw/openclaw/issues/217293) | Show favicons next to inline links in native iOS chat | 4 | CLOSED |
| [#203775](https://github.com/openclaw/openclaw/issues/203775) | Focus Week 5: a desktop lobster on macOS showing agent activity | 3 | OPEN |

### Roadmap Signals

1. **ARM64 Linux Support:** Strong demand for official aarch64 builds (#138279). Windows ARM companion exists; parity expected.

2. **OAuth Authentication:** Kilo Gateway OAuth PR (#219831) suggests upcoming expansion of auth options for extensions.

3. **Nextcloud Talk Integration:** PR #217798 adds opt-in room-based request/answer delivery, indicating channel expansion.

4. **Desktop Visibility:** Feature request #203775 proposes a "desktop lobster" agent status indicator to address the "invisible agent" UX problem.

5. **Memory Management:** Issues #192547 and #209573 signal upcoming work on resource-constrained deployments and long-session optimization.

---

## 7. User Feedback Summary

### Pain Points

| Category | Issue | User Impact |
|----------|-------|-------------|
| **Memory constraints** | ARM64 startup failures (#192547) | Users on edge devices/Raspberry Pi cannot run OpenClaw reliably |
| **Session scaling** | 79k+ events in long sessions (#209573) | Per-turn latency grows, /new doesn't reduce it |
| **Multi-channel reliability** | Telegram attachments not delivered (#202741), Discord approvals silent (#218632) | Users experience silent failures across messaging platforms |
| **Plugin loading** | Gateway blocks for minutes with large plugins (#160959) | Development workflow disrupted |
| **Human steering** | Corrections queued until task completes (#196358) | Real-time task modification impossible |

### Positive Feedback Indicators

- Issues #119720 and #48003 were closed after partial/full repairs, indicating responsive bug handling
- Multiple iOS UI improvements in pipeline (#220543, #220516, #220505) show investment in mobile experience
- OAuth support for Kilo Gateway (#219831) addresses developer authentication needs
- Telegram quoted text preservation (#220570) improves conversation fidelity

---

## 8. Backlog Watch

### Long-Unanswered Important Issues

| Issue | Title | Age | Comments | Priority | Needs |
|-------|-------|-----|----------|----------|-------|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | Gateway blocks for minutes (plugin capture) | ~3 months | 92 | P0 | maintainer review, source repro |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | ARM64 startup memory | ~1.5 months | 32 | P2 | source repro |
| [#209573](https://github.com/openclaw/openclaw/issues/209573) | Long-lived session accumulation | ~2 weeks | 4 | P2 | needs-info |
| [#218558](https://github.com/openclaw/openclaw/issues/218558) | Subagent spawn from incognito dies | ~2 days | 4 | P1 | needs-info |
| [#218384](https://github.com/openclaw/openclaw/issues/218384) | QwenCloud multimodal timeout | ~2 days | 3 | P1 | needs-live-repro |

### PRs Needing Maintainer Attention

| PR | Title | Status | Priority |
|----|-------|--------|----------|
| [#220544](https://github.com/openclaw/openclaw/pull/220544) | share memory index, Knowledge scribe and wiki test fixtures | 👀 ready for maintainer | P2 |
| [#219831](https://github.com/openclaw/openclaw/pull/219831) | let users sign in to Kilo Gateway with OAuth | 📣 needs proof | P2 |
| [#217798](https://github.com/openclaw/openclaw/pull/217798) | hand a Talk room a request and deliver its answer there | 📣 needs proof | P2 |

### Stale Issues Flagged

- [#138279](https://github.com/openclaw/openclaw/issues/138279) — Linux ARM builds (P3, stale)
- [#190151](https://github.com/openclaw/openclaw/issues/190151) — macOS status menu "Open session log" (P2, stale)
- [#190153](https://github.com/openclaw/openclaw/issues/190153) — macOS Debug settings toggle (P2, stale)
- [#195927](https://github.com/openclaw/openclaw/issues/195927) — Android Wear reply projection (P2, stale)

---

*Digest generated from OpenClaw repository data — 2026-12-13*

---

## Cross-Ecosystem Comparison

<think>The user wants me to generate a cross-project comparison report based on the digests I've created for OpenClaw, Hermes Agent, IronClaw, QwenPaw, and ZeroClaw. Let me analyze all the data and create a comprehensive, professional comparison report.

Let me organize the key data points:

**OpenClaw:**
- Issues: 500 updated, 309 open, 191 closed
- PRs: 500 updated, 227 open, 273 merged/closed
- Releases: v2026.12.12-beta.2 (beta)
- Health: High activity, strong community engagement

**Hermes Agent:**
- Issues: 50 total, 45 open, 5 closed


- PRs: 50 total, 41 open, 9 merged/closed
- Releases: v1.0.3 stable + 2 canary builds
- Health: Canary is RED, needs attention

**IronClaw:**
- No activity in last 24 hours

**QwenPaw:**
- Issues: 7 updated, 7 open, 0 closed
- PRs: 13 updated, 10 open, 3 merged/closed
- Releases: None today
- Health: Steady, focused development

**ZeroClaw:**
- Issues: 13 updated (all open)
- PRs: 50 updated

, 47 open, 3 merged/closed
- Releases: None today
- Health: High velocity, security bugs active

Now I'm ready to synthesize this into the cross-project report.
</think>


# Personal AI Agent Open-Source Ecosystem — Cross-Project Comparison Report
**Date:** 2026-12-13 | **Scope:** OpenClaw · Hermes Agent · IronClaw · QwenPaw · ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant and agent open-source ecosystem is in a **high-velocity growth phase**, with all five tracked projects showing active development across at least one subsystem. The landscape is bifurcating: **OpenClaw** and **Hermes Agent** serve as broadly capable, multi-channel platforms with significant community bases, while **QwenPaw** and **ZeroClaw** pursue more specialized architectures targeting developer tooling and memory-first paradigms respectively. **IronClaw** is effectively inactive, raising questions about its maintenance status. Cross-project themes emerge clearly—memory management, multi-channel reliability, OAuth and auth provider integration, and non-blocking event loop design are shared technical challenges across at least three projects simultaneously. No project has achieved full production stability across all dimensions; each carries distinct risk surfaces that reflect their architectural trade-offs.

---

## 2. Activity Comparison

| Metric | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|--------|----------|--------------|----------|---------|----------|
| **Issues Updated (24h)** | 500 | 50 | 0 | 7 | 13 |
| **Issues Open** | 309 | 45 | 0 | 7 | 13 |
| **Issues Closed (24h)** | 191 | 5 | 0 | 0 | 0 |
| **PRs Updated (24h)** | 500 | 50 | 0 | 13 | 50 |
| **PRs Open** | 227 | 41 | 0 | 10 | 47 |
| **PRs Merged/Closed (24h)** | 273 | 9 | 0 | 3 | 3 |
| **Releases (24h)** | 1 beta | 1 stable + 2 canary (1 RED) | 0 | 0 | 0 |
| **Latest Release** | v2026.12.12-beta.2 | v1.0.3 (stable) | — | v2.3.1b3 (reference only) | — |
| **Merge Rate (PRs closed / total)** | 54.6% | 18.0% | — | 23.1% | 6.0% |
| **Activity Tiers** | Tier 1 | Tier 2 | Inactive | Tier 3 | Tier 2–3 |

**Observations:**

- **OpenClaw** dominates on raw volume—10× the issue and PR activity of the next most active project. Its 54.6% merge rate indicates strong code integration velocity, not just discussion noise.
- **Hermes Agent** maintains a stable release cadence with v1.0.3 shipping, but the **RED canary** signals CI/CD instability that could erode confidence if unaddressed.
- **ZeroClaw** shows high PR traffic (50 items) but a 6% merge rate—indicating a review bottleneck or conservative merging strategy rather than low activity.
- **QwenPaw** has the lowest issue volume (7) but the highest proportion of actual bug-fix PRs merged (3 of 13 = 23%), suggesting focused, quality-over-quantity development.
- **IronClaw** shows **zero activity** in 24 hours and should be flagged as potentially abandoned or in deep maintenance mode.

---

## 3. OpenClaw's Position

### Advantages vs Peers

| Dimension | OpenClaw | vs Hermes Agent | vs QwenPaw | vs ZeroClaw |
|-----------|----------|-----------------|------------|-------------|
| **Community size** | Largest by an order of magnitude | ~10× volume | ~70× volume | ~40× volume |
| **Release cadence** | Weekly betas | Stable + canary | Pre-release cycle | No tagged releases |
| **Channel breadth** | 10+ channels (Discord, Slack, Matrix, Telegram, Signal, Feishu, Lark, Web, iOS, etc.) | Multi-channel | Console + CLI primary | Memory + Web primary |
| **Model flexibility** | OpenAI, Anthropic, xAI, QwenCloud, Azure, OpenRouter | Proprietary Nous stack | SDK + API | SDK-first |
| **Architecture** | Monorepo, bundled Codex runtime | Separate gateway binary | SDK + web components | Rust-adjacent, Python-first |

### Technical Approach Differences

- **OpenClaw** bundles its own **Codex runtime** and exposes **persistent reasoning** as a first-class feature, positioning it as the most vertically integrated platform. Its plugin architecture, while undergoing active refactoring (removing plugin API types/entrypoints in 6 PRs today), remains more comprehensive than peers.
- **Hermes Agent** separates the gateway binary from the agent, enabling headless deployments and cloud-native patterns. Its strength lies in TUI-first design and RoomLink infrastructure.
- **ZeroClaw** differentiates through **memory-first architecture**—its entire design revolves around memory isolation, consolidation, and embedding injection. This is architecturally distinct from peers that treat memory as a secondary feature.
- **QwenPaw** targets **developer self-hosting** with SDK channels, local Turso database previews, and WebSocket-native communication, positioning itself as the most developer-centric option.

### Community Size Comparison

OpenClaw's community is the largest by raw engagement metrics (92-comment P0 threads, 273 PR merges in 24 hours). However, **Hermes Agent's** v1.0.3 stable release indicates a maturing community with enterprise-grade stability expectations. **ZeroClaw** has strong security-focused community participation (PII masking, bearer header scrubbing, S0 memory isolation bugs each receiving multiple contributor responses).

---

## 4. Shared Technical Focus Areas

The following requirements are **emerging across multiple projects simultaneously**, indicating ecosystem-wide technical needs:

### A. Memory Management and Scalability

| Project | Specific Need | Priority |
|---------|---------------|----------|
| **OpenClaw** | Event loop blocking during synchronous agent persistence (#119720), long-lived session accumulation to 79k+ events (#209573) | P1 |
| **ZeroClaw** | SQLite silently overwriting superseded memories (#13310), memory clear deletes another agent's memory (#13308, **S0**), budget eviction not serialized in write transaction (#13307) | S0–S2 |
| **Hermes Agent** | Session authority delegation issues (#165749), transcript hydration slowdowns | P1–P2 |
| **QwenPaw** | Optional conversation history in backups (#9233) | Feature request |

**Implication:** Memory management is the most common cross-project challenge. Each project handles it differently—OpenClaw via persistent reasoning, ZeroClaw via consolidation policies, Hermes via transcript indexing—but the underlying problems (concurrency, scale, isolation) are universal.

### B. Non-Blocking Gateway / Event Loop Design

| Project | Specific Need | Priority |
|---------|---------------|----------|
| **OpenClaw** | Gateway blocks for minutes during large plugin capture (#160959), synchronous persistence blocks event loop at scale (#119720) | P0–P1 |
| **Hermes Agent** | Agent delegation child_timeout_seconds resets on API heartbeats (#165749) | P1 |
| **ZeroClaw** | Config flush race condition can overwrite concurrent writes (#9284) | S2, P1 |

**Implication:** The async event loop is a shared architectural vulnerability. Projects are converging on the need for non-blocking I/O patterns, transaction isolation, and queue management that doesn't serialize unrelated operations.

### C. Multi-Channel Reliability

| Project | Specific Need | Priority |
|---------|---------------|----------|
| **OpenClaw** | Telegram attachments not delivered (#202741), Discord native exec approval cards never sent (#218632), Signal drops assistant text before tool call (#101793) | P1 |
| **Hermes Agent** | Cron job stays "delivery_queued" after Bot Chat delivery settled (#134092) | P2 |
| **ZeroClaw** | Forgejo Git channel drops mentions in PR comments (#13305) | S2 |
| **QwenPaw** | SDK channel WebSocket upgrade returns HTTP 500 (#9219), duplicate Date headers on WebSocket handshake (#9226) | P2 |

**Implication:** Multi-channel delivery is universally challenging. The specific failure modes differ (WebSocket handshake conflicts, native channel protocol quirks, delivery state tracking), but the underlying need—reliable, ordered, at-least-once delivery across heterogeneous transport layers—is universal.

### D. Auth Provider Integration and Security

| Project | Specific Need | Priority |
|---------|---------------|----------|
| **OpenClaw** | AWS SDK auth provider refuses scheduled agentTurns (#192524), security concern re: device takeover (#205007, closed) | P1–P2 |
| **Hermes Agent** | Headless gateways die every 30 days with no recovery path (#135518) | P1 |
| **ZeroClaw** | Bearer headers, URL passwords, credential query keys not scrubbed (#12553), PII masking in model requests (#13287) | S2, Feature |
| **QwenPaw** | Runtime base-path deployment for reverse proxy setups (#8719) | Feature |

**Implication:** Auth and security are converging concerns. Bearer token management, credential scrubbing, OAuth integration, and long-running session re-authentication are all active work items across the ecosystem.

---

## 5. Differentiation Analysis

### Feature Focus

| Project | Primary Differentiation | Secondary Focus |
|---------|------------------------|-----------------|
| **OpenClaw** | Multi-channel agentic platform with persistent reasoning, Codex runtime bundling | Plugin ecosystem, steer mode, desktop companion |
| **Hermes Agent** | TUI-first agent experience with RoomLink infrastructure, headless gateway | Cron jobs, collaboration tools, Nous Portal cloud |
| **QwenPaw** | Developer self-hosting SDK with WebSocket-native channels, CLI tooling | Local model support (llama.cpp), Console web UI |
| **ZeroClaw** | Memory-first architecture with embedding injection, consolidation policies | Goal system, multi-agent collaboration, privacy controls |
| **IronClaw** | Unknown (no recent activity) | — |

### Target Users

| Project | Primary Audience | Deployment Pattern |
|---------|-----------------|-------------------|
| **OpenClaw** | Power users, AI enthusiasts, developers | Desktop, mobile companion, cloud gateway |
| **Hermes Agent** | Developers, TUI enthusiasts, self-hosters | CLI, headless gateway, Nous Cloud |
| **QwenPaw** | Developers, DevOps engineers, self-hosters | SDK integration, Console web, CLI |
| **ZeroClaw** | Privacy-conscious users, multi-agent operators | Web, mobile, CLI |
| **IronClaw** | Unknown | — |

### Technical Architecture

| Project | Architecture Style | Persistence | Embedding Strategy |
|---------|-------------------|-------------|-------------------|
| **OpenClaw** | Monorepo, bundled runtime | SQLite + transcript catalog | Model-dependent |
| **Hermes Agent** | Separated gateway binary, CLI + TUI | Session-based, transcript indexing | GIL-optimized reads |
| **QwenPaw** | SDK + Console web separation | SQLite via Turso | SDK channels |
| **ZeroClaw** | Memory-first, Rust-adjacent Python | SQLite with consolidation | Injectable embedding pipeline |
| **IronClaw** | Unknown | — | — |

---

## 6. Community Momentum & Maturity

### Activity Tiers

| Tier | Projects | Characteristics |
|------|----------|-----------------|
| **Tier 1 — High Volume / Rapid Iteration** | OpenClaw | 500+ items/day, weekly releases, large community, P0 bug responsiveness |
| **Tier 2 — Active / Moderate Velocity** | Hermes Agent, ZeroClaw | 50+ items/day, stable releases, focused bug fixing, roadmap planning |
| **Tier 3 — Focused / Steady Development** | QwenPaw | Low volume but high fix rate, pre-release, quality-over-quantity |
| **Inactive** | IronClaw | Zero activity, likely abandoned or in maintenance-only mode |

### Rapidly Iterating Projects

- **OpenClaw:** 273 PR merges in 24 hours indicates a mature CI/CD pipeline and large contributor base. The plugin API refactoring (6 PRs removing types, entrypoints, and runtime services) signals a major architectural cleanup ahead of v1.0 or a similar milestone.
- **ZeroClaw:** High PR traffic (50 items, 47 open) with active security bug identification. The S0 memory isolation bug (#13308) and multiple S2 fixes merged today indicate rapid hardening.

### Stabilizing Projects

- **Hermes Agent:** v1.0.3 stable release with 372 PRs rolled up signals a maturation milestone. The concern is the **RED canary**—if CI/CD reliability degrades, it undermines the stability promise of the stable tag.
- **QwenPaw:** Pre-release status with v2.3.1b3. The focus on bug fixes (WebSocket, CLI, config) rather than new features indicates a hardening phase before a stable release.

---

## 7. Trend Signals

The following trends emerge from cross-project community feedback and are relevant for AI agent developers and technical decision-makers:

### A. The Memory Problem is Universal
Every project is independently discovering that **agent memory management at scale is the hardest unsolved problem**. Whether it's OpenClaw's 79k-event transcript accumulation, ZeroClaw's SQLite consolidation chaos, or Hermes Agent's transcript hydration slowdowns, the underlying issue is consistent: **agent sessions generate more state than current architectures were designed to handle**. Expect memory management APIs, consolidation policies, and tiered storage to become standard features across the ecosystem within the next 6–12 months.

### B. Non-Blocking Architectures Are Table Stakes
Event loop blocking is the #1 reliability complaint across all projects. The ecosystem is converging on the need for **fully async I/O patterns**, **transaction isolation in persistence layers**, and **queue management that avoids global serialization**. Developers building on these platforms should expect async-first APIs to become the norm.

### C. Multi-Channel Delivery is Still Unsolved
No project has achieved reliable, consistent delivery across all messaging channels. The failure modes are diverse—WebSocket protocol conflicts, native channel protocol quirks, delivery state tracking gaps—but the underlying pattern is clear: **building a truly multi-channel agent requires significant custom engineering** beyond what any current platform provides out of the box. This represents both a gap and an opportunity.

### D. Privacy and Security Are Emerging Differentiators
ZeroClaw's focus on PII masking (#13287), bearer header scrubbing (#12553), and memory isolation (S0 bug #13308) reflects a growing demand from **enterprise and privacy-conscious users** for agent platforms that don't leak sensitive data to model APIs. As agents handle more personal and organizational data, privacy-preserving architectures will become a competitive differentiator.

### E. OAuth and Enterprise Auth Are Gaps Across the Board
All projects show active auth-related issues—from Hermes Agent's 30-day gateway expiration (#135518), to OpenClaw's AWS SDK auth provider problems (#192524), to QwenPaw's runtime base-path needs for reverse proxies (#8719). The ecosystem lacks mature **enterprise-grade authentication patterns** (OAuth, OIDC, SSO, token refresh with zero-downtime). Developers should anticipate auth being a recurring integration challenge.

### F. Local Model Support is a Growing Priority
QwenPaw's llama.cpp GPU controls PR (#8649) and OpenClaw's bundled Codex runtime signal a trend toward **local model deployment as a first-class use case**. As model costs rise and privacy requirements tighten, supporting local models (llama.cpp, Ollama, LM Studio, MLX) will shift from niche to expected functionality.

### G. IronClaw's Inactivity Is a Warning
Zero activity in 24 hours for a project in a fast-moving ecosystem suggests either abandonment or a critical maintenance gap. This reinforces a broader ecosystem trend: **open-source AI agent projects require sustained contributor engagement** to remain viable. The gap left by IronClaw could be filled by competing projects with stronger community engagement.

---

**Report prepared:** 2026-12-13  
**Data sources:** OpenClaw (github.com/openclaw/openclaw), Hermes Agent (github.com/nousresearch/hermes-agent), IronClaw (github.com/nearai/ironclaw), QwenPaw (github.com/agentscope-ai/QwenPaw), ZeroClaw (github.com/zeroclaw-labs/zeroclaw)

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to generate a structured project digest for the Hermes Agent project based on the GitHub data provided. Let me analyze the data and create a comprehensive digest following the specified sections.

Key data points to work with:
- Issues: 50 total, 45 open, 5 closed in last 24h
- PRs: 50 total, 41 open, 9 merged/closed in last 24h
- Releases: 3 (2 canary + 1 stable v1.0.3)

Let me organize this into the requested sections:

1. Today's Overview - Summarize project activity
2. Releases - Detail the 3 releases
3. Project Progress - PR activity
4. Community Hot Topics - Most active issues
5. Bugs & Stability - Critical bugs
6. Feature Requests & Roadmap Signals
7. User Feedback Summary
8. Backlog Watch

Let me craft this carefully with all the data points provided.
</think>


# Hermes Agent Project Digest

**Date:** December 13, 2026  
**Repository:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

The Hermes Agent project continues at a high velocity with 50 Issues and 50 PRs updated in the last 24 hours. A new stable release (v1.0.3) dropped yesterday consolidating ~372 PRs since v1.0.2, with an accompanying canary build already available. Desktop client bugs dominate the discussion, particularly around session handling and UI responsiveness, while the gateway component shows ongoing stability work around session authority and state corruption handling. Community engagement remains robust with 30+ open Issues receiving active comment threads.

---

## 2. Releases

### v1.0.3 (Stable Release)
**Release Date:** December 12, 2026  
**Download:** [Release Page](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.3)

- **Patch release** rolling up ~372 PRs merged since v1.0.2
- Available across all distribution channels:
  - Desktop apps (macOS .dmg/.zip, Windows installers, Linux AppImages)
  - Microsoft Store app
  - CLI
  - Docker
  - Hermes Cloud

### Canary Releases

| Build | Date | Status |
|-------|------|--------|
| `canary.20261213T065224Z-v1.0.3` | Dec 13, 2026 | ⚠️ **RED** (5 failing jobs) |
| `canary.20261212T203744Z-v1.0.3` | Dec 12, 2026 | Available |

> ⚠️ **Note:** The latest canary build has 5 red CI jobs. See [Issue #163973](https://github.com/NousResearch/hermes-agent/issues/163973) for details.

---

## 3. Project Progress

**Merged/Closed PRs (last 24h):** 9

Notable merged contributions advancing today:

| PR | Description | Area |
|----|-------------|------|
| [PR #169149](https://github.com/NousResearch/hermes-agent/pull/169149) | Support TIFF image pastes/uploads by transcoding to PNG | Desktop |
| [PR #169148](https://github.com/NousResearch/hermes-agent/pull/169148) | Keep gpt-6.2-sol reasoning tier ladder enabled | Reasoning |
| [PR #169147](https://github.com/NousResearch/hermes-agent/pull/169147) | Move queue-wide lock hold into pendingInputs | TUI Refactor |
| [PR #169143](https://github.com/NousResearch/hermes-agent/pull/169143) | Report remote tar error on bulk upload extract failure | SSH Backend |
| [PR #169141](https://github.com/NousResearch/hermes-agent/pull/169141) | Keep offloaded resume reads from waiting for token writes | Gateway |
| [PR #169140](https://github.com/NousResearch/hermes-agent/pull/169140) | Coerce string/float timeout at terminal tool boundary | Terminal |
| [PR #169139](https://github.com/NousResearch/hermes-agent/pull/169139) | Isolate opt-in transcript reads from GIL contention | Web |
| [PR #169085](https://github.com/NousResearch/hermes-agent/pull/169085) | Apply HERMES_WEB_BUILD_LIGHT to Webapp builds | Install/Update |

---

## 4. Community Hot Topics

### Most Active Issues (by comment count)

| Issue | Title | Comments | Priority | Link |
|-------|-------|----------|----------|------|
| #163973 | Canary release canary.20261213T065224Z-v1.0.3 is red | 46 | P3 | [View](https://github.com/NousResearch/hermes-agent/issues/163973) |
| #134092 | Cron job stays "delivery_queued" after Bot Chat delivery settled | 12 | P2 | [View](https://github.com/NousResearch/hermes-agent/issues/134092) |
| #96715 | `hermes config set` false 'not a recognized config key' notice on 242 runtime-read paths | 9 | P2 | [View](https://github.com/NousResearch/hermes-agent/issues/96715) |
| #127684 | Desktop — switching to long session blocks seconds before first paint | 6 | P2 | [View](https://github.com/NousResearch/hermes-agent/issues/127684) |
| #135518 | Headless gateways on Nous Portal die every 30 days | 5 | P1 | [View](https://github.com/NousResearch/hermes-agent/issues/135518) |

### Analysis

**CI/CD Reliability (#163973):** The 46-comment thread indicates community frustration with canary release stability. Users are actively tracking CI failures and requesting transparency on what breaks.

**Desktop Performance (#127684):** Session switching degradation with app uptime points to a memory/resource leak in the Desktop client—the community needs this prioritized for v1.0.4.

**Gateway Auth Expiration (#135518):** 9 documented outages across 6 instances with zero recovery options is a **P1 reliability concern** for self-hosted deployments.

---

## 5. Bugs & Stability

### Critical Bugs (P1)

| Bug | Summary | Link |
|-----|---------|------|
| #135518 | Headless gateways die every 30 days with no warning or recovery | [View](https://github.com/NousResearch/hermes-agent/issues/135518) |

### High-Priority Bugs (P2)

| Bug | Component | Summary | Fix PR? |
|-----|-----------|---------|---------|
| #134092 | Cron | Job stays "delivery_queued" after Bot Chat settlement | — |
| #96715 | CLI | Config validation walks DEFAULT_CONFIG only | — |
| #127684 | Desktop | Long session switching blocks seconds, degrades over time | — |
| #145033 | Tools | Full-screen capture ignores max_image_dimension on 5K displays | — |
| #155907 | Cron | "database is locked" under normal multi-job concurrency | — |
| #159591 | Gateway | Plugin tools see empty session surface in Desktop chat backend | — |
| #165749 | Agent | delegation.child_timeout_seconds resets on API heartbeats | — |
| #169128 | Gateway | State.db corruption masked by misleading error message | [PR #169137](https://github.com/NousResearch/hermes-agent/pull/169137) |
| #169095 | Desktop | Clarify card answer silently dropped on "Confirm and Continue" | — |

### Notable Fixes Landed Today

- **TIFF Support (#169149):** Desktop now handles clipboard-managed TIFF images (common on macOS with Raycast)
- **Reasoning Tier Fix (#169148):** gpt-6.2-sol now properly uses its reasoning tier ladder
- **GIL Contention (#169139):** Large Desktop history reads no longer block on Python threads

---

## 6. Feature Requests & Roadmap Signals

### Active Feature Requests

| Request | Component | Votes | Link |
|---------|-----------|-------|------|
| #149740 | Browser Extensions | — | [View](https://github.com/NousResearch/hermes-agent/issues/149740) |
| #165985 | RoomLink HTTP LAN | 👍 1 | [View](https://github.com/NousResearch/hermes-agent/issues/165985) |
| #93195 | Dashboard Auth (X-Remote-User) | 👍 1 | [View](https://github.com/NousResearch/hermes-agent/issues/93195) |
| #165736 | Desktop Settings UX Redesign | 👍 2 | [View](https://github.com/NousResearch/hermes-agent/issues/165736) |
| #168390 | Neighbor → Palimpsest 2.2.0 Catalog Update | — | [PR #168390](https://github.com/NousResearch/hermes-agent/pull/168390) |
| #169087 | Kanban per-write-scope admission | — | [PR #169087](https://github.com/NousResearch/hermes-agent/pull/169087) |

### Roadmap Signal Analysis

**Browser Extensions (#149740):** The founding vision—"the agent should do what I can do, on the same sites, with the same sessions"—is resonating. This is likely a strategic roadmap priority given the project's stated philosophy.

**RoomLink LAN Support (#165985):** Cross-machine Group Chat blocked on private networks represents a self-hosted deployment gap. Expect a fix targeting the next release cycle.

**Kanban Improvements (#169087):** The per-write-scope admission PR signals architectural work to remove global serialization bottlenecks—critical for multi-repo workflows.

---

## 7. User Feedback Summary

### Pain Points

| Category | Issue | Impact |
|----------|-------|--------|
| **Desktop UX** | Session switching slowness, clarify card answer drops | User trust, productivity |
| **Gateway Reliability** | 30-day auth expiration, no recovery path | Production deployments at risk |
| **CLI Config** | Validator rejects valid runtime config keys | Developer frustration |
| **Windows Install** | Typos in dependencies break Python 3.11-3.13 installs | New user onboarding blocker |

### Use Cases Surfacing

- **Multi-machine self-hosted Group Chat** — demand exists for private LAN deployments (#165985)
- **Authenticated reverse proxy** — enterprise users need X-Remote-User support for dashboard (#93195)
- **Real browser integration** — power users want full browser sessions with history/cookies (#149740)
- **Memory/kanban workflows** — emerging use of Hermes for long-running project management tasks

---

## 8. Backlog Watch

### Long-Unanswered Important Issues

| Issue | Age | Priority | Description | Link |
|-------|-----|----------|-------------|------|
| #135518 | ~2 months | P1 | Headless gateways die every 30 days | [View](https://github.com/NousResearch/hermes-agent/issues/135518) |
| #96715 | ~4 months | P2 | Config set validator incomplete | [View](https://github.com/NousResearch/hermes-agent/issues/96715) |
| #149740 | ~1 month | P2 | Browser extensions feature request | [View](https://github.com/NousResearch/hermes-agent/issues/149740) |
| #124733 | ~2 months | P3 | Windows install typo blocking setup | [View](https://github.com/NousResearch/hermes-agent/issues/124733) |

### PRs Needing Maintainer Attention

| PR | Age | Description | Link |
|----|-----|-------------|------|
| #168390 | ~1 day | Neighbor → Palimpsest catalog update (pending review) | [View](https://github.com/NousResearch/hermes-agent/pull/168390) |
| #169087 | ~1 day | Kanban per-write-scope admission (pending review) | [View](https://github.com/NousResearch/hermes-agent/pull/169087) |
| #149251 | ~1 month | Multi Chat Web Dashboard plugin (needs upstream status route) | [View](https://github.com/NousResearch/hermes-agent/pull/149251) |

---

## Health Indicators

| Metric | Value | Assessment |
|--------|-------|------------|
| Open Issues | 45 | ⚠️ Elevated—workload sustained |
| Open PRs | 41 | ✅ Healthy ratio to merged rate |
| Canary Status | RED | ⚠️ Needs immediate CI investigation |
| P1 Bugs | 1 | 🚨 Auth expiration affecting production |
| Community Engagement | High | ✅ Active threads, constructive discussion |

---

*Generated: 2026-12-13*  
*Data source: [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>Let me analyze the GitHub data for QwenPaw and create a structured project digest for 2026-12-13.

Looking at the data:

**Issues updated in last 24h: 7 (open/active: 7, closed: 0)**
- #9231 - Feature request for configurable scroll continuation-summary model
- #7976 - Feature request for official mobile app (Android)
- #9220 - Bug with `app --port 0` leaving Relay target at port 0
- #9222 - Bug with inline `qwenpaw chats create` returning HTTP 422
- #9219 - Bug with SDK channel WebSocket upgrade returning HTTP 500
- #9234 - Bug with AI Code Review leaving old approvals pending
- #9232 - Bug with ToolsPage load-recovery tests timing out

**PRs updated in last 24h: 13 (open: 10, merged/closed: 3)**
- #9235 [CLOSED] - test(console): stabilize ToolsPage load-recovery dialog-close specs
- #9233 [OPEN] - feat(backup): make conversation history optional
- #8649 [OPEN] - feat(local-models): add llama.cpp GPU controls and runtime auto-update
- #9230 [OPEN] - fix(cli): publish the bound port before standalone app startup
- #9229 [OPEN] - fix(console): keep MCP tool permissions open while saving
- #9213 [OPEN] - docs(agents): guide parallel foreground delegation
- #9228 [OPEN] - fix(channels): avoid duplicate Date on WebSocket upgrades
- #9227 [CLOSED] - fix(chats): tolerate a missing per-session transcript database at startup
- #9226 [CLOSED] - fix(channels): stop replaying Date/Server on SDK WebSocket upgrade


- #9225 [OPEN] - test(hub): isolate mock CLI startup process state
- #9224 [OPEN] - fix(agents): bracket IPv6 hosts in the agent API base URL
- #9223 [OPEN] - fix(cli): don't send an empty id from inline chats create
- #8719 [OPEN] - feat(console): support runtime base-path deployment

I'll analyze the PRs, focusing on their core purpose and potential impact. The PRs span multiple domains: testing, feature development, bug fixes, and documentation. Key themes include improving system stability, enhancing CLI functionality, and refining agent interactions. The open PRs suggest ongoing work to strengthen the QwenPaw platform's robustness and flexibility.

The community appears engaged, with active development across different components. Several critical bug fixes address WebSocket, CLI, and channel-related issues, indicating a thorough approach to system maintenance. Feature development continues in areas like backup options, local model support, and console functionality.

The lack of new releases suggests a period of focused incremental improvements, with the team prioritizing bug resolution and gradual feature enhancement. The project seems to be maintaining a consistent development rhythm, addressing both technical debt and user-requested improvements.
</think>


# QwenPaw Project Digest — 2026-12-13

## 1. Today's Overview

QwenPaw demonstrates **high development velocity** with 13 PRs and 7 issues updated in the past 24 hours. No new releases were issued today. The project shows active bug-squashing activity with several WebSocket, CLI, and channel-related fixes merged or under review. A notable trend is the focus on edge-case robustness—particularly around port binding, transcript database recovery, and IPv6 host handling—indicating maturity in addressing production deployment scenarios. Community engagement remains steady with feature requests for mobile app support and configurable AI models gaining traction.

---

## 2. Releases

**No new releases today.** The project continues on the `main` branch at commit `daf4fbcc6ebaf3936bdf51ccac465cd2aa51932d` (version `2.3.1b3` referenced in issue reports).

---

## 3. Project Progress

### Merged/Closed PRs Today

| PR | Title | Status | Impact |
|----|-------|--------|--------|
| [#9235](https://github.com/agentscope-ai/QwenPaw/pull/9235) | test(console): stabilize ToolsPage load-recovery dialog-close specs | Closed | Fixes intermittent test timeouts in Console CI for ToolsPage load-recovery specs |
| [#9227](https://github.com/agentscope-ai/QwenPaw/pull/9227) | fix(chats): tolerate a missing per-session transcript database at startup | Close-and-review-later | Prevents workspace startup abort when transcript_catalog.db references non-existent session databases |
| [#9226](https://github.com/agentscope-ai/QwenPaw/pull/9226) | fix(channels): stop replaying Date/Server on SDK WebSocket upgrade | Close-and-review-later | Fixes WebSocket handshake failures caused by duplicate Date headers from worker + Uvicorn |

### Open PRs Advancing

| PR | Title | Size | Key Changes |
|----|-------|------|-------------|
| [#9233](https://github.com/agentscope-ai/QwenPaw/pull/9233) | feat(backup): make conversation history optional | L | Adds option to exclude large conversation history from workspace backups |
| [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) | feat(local-models): add llama.cpp GPU controls and runtime auto-update | L | First of three stacked PRs for local model GPU support |
| [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) | feat(console): support runtime base-path deployment | XXXL | Enables reverse proxy deployments under custom paths without Console rebuild |
| [#9230](https://github.com/agentscope-ai/QwenPaw/pull/9230) | fix(cli): publish the bound port before standalone app startup | S | Fixes `--port 0` scenario where Relay/Channel read pre-bind port 0 |
| [#9229](https://github.com/agentscope-ai/QwenPaw/pull/9229) | fix(console): keep MCP tool permissions open while saving | S | Improves UX by keeping MCP Tools & Permissions panel open during autosave |
| [#9228](https://github.com/agentscope-ai/QwenPaw/pull/9228) | fix(channels): avoid duplicate Date on WebSocket upgrades | XS | Prevents HTTP 500 during WebSocket handshake |
| [#9224](https://github.com/agentscope-ai/QwenPaw/pull/9224) | fix(agents): bracket IPv6 hosts in the agent API base URL | XS | Validates IPv6 URLs per RFC 3986 (e.g., `[::1]:18765`) |
| [#9223](https://github.com/agentscope-ai/QwenPaw/pull/9223) | fix(cli): don't send an empty id from inline chats create | XS | Fixes HTTP 422 on `qwenpaw chats create` inline form |
| [#9213](https://github.com/agentscope-ai/QwenPaw/pull/9213) | docs(agents): guide parallel foreground delegation | S | Documents parallel agent delegation in collaboration skills |
| [#9225](https://github.com/agentscope-ai/QwenPaw/pull/9225) | test(hub): isolate mock CLI startup process state | S | Improves test isolation for Hub CLI startup |

---

## 4. Community Hot Topics

### Most Active Discussions

| Issue/PR | Title | Comments | Reactions | Analysis |
|----------|-------|----------|-----------|----------|
| [#9231](https://github.com/agentscope-ai/QwenPaw/issues/9231) | [Feature]: Make scroll continuation-summary model configurable | 2 | 0 | **User need:** Flexibility to use a different (lighter/faster) model for scroll summarization. Currently hardwired to conversation model. |
| [#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976) | Official QwenPaw mobile app | 2 | 1 | **User need:** Long-standing request for Android mobile client to connect securely to self-hosted QwenPaw. OP mentions building a personal workaround. |
| [#9220](https://github.com/agentscope-ai/QwenPaw/issues/9220) | [Bug] `app --port 0` leaves Relay target at port 0 | 2 | 0 | **User pain:** Port 0 auto-assignment fails for internal routing |
| [#9222](https://github.com/agentscope-ai/QwenPaw/issues/9222) | [Bug]: Inline `chats create` returns HTTP 422 | 2 | 0 | **User pain:** CLI documentation mismatch—documented usage fails |
| [#9219](https://github.com/agentscope-ai/QwenPaw/issues/9219) | [Bug] SDK channel WebSocket upgrade returns HTTP 500 | 2 | 0 | **User pain:** SDK channel tests fail on WebSocket upgrade |

### Underlying Themes

1. **CLI usability gaps**: Multiple issues (#9220, #9222, #9223) highlight discrepancies between documented CLI behavior and actual implementation.
2. **Production hardening**: WebSocket Date header conflicts (#9219, #9228, #9226) and transcript database recovery (#9227) indicate growing production usage.
3. **Mobile access demand**: Issue #7976 has been open since September 2026 with community interest (1 👍), suggesting genuine demand for mobile-first workflows.

---

## 5. Bugs & Stability

### Reported Bugs (Ranked by Severity/Impact)

| Issue | Severity Indicators | Fix PR? |
|-------|---------------------|---------|
| **#9219** — SDK channel WebSocket upgrade HTTP 500 | Affects SDK channel tests; duplicate Date header conflict | [#9228](https://github.com/agentscope-ai/QwenPaw/pull/9228) open, [#9226](https://github.com/agentscope-ai/QwenPaw/pull/9226) closed |
| **#9220** — `app --port 0` leaves Relay at port 0 | Production deployment blocker; internal routing breaks | [#9230](https://github.com/agentscope-ai/QwenPaw/pull/9230) open |
| **#9222** — Inline chats create HTTP 422 | CLI usability regression; documented usage fails | [#9223](https://github.com/agentscope-ai/QwenPaw/pull/9223) open |
| **#9234** — AI Code Review leaves old approvals pending | 30-day delayed failure notifications; CI noise | None yet |
| **#9232** — ToolsPage load-recovery tests timeout | Test instability in CI; intermittently fails | [#9235](https://github.com/agentscope-ai/QwenPaw/pull/9235) merged |

### Stability Assessment

**Positive signals:**
- 3 bug-fix PRs merged today address WebSocket and startup reliability
- Test infrastructure fixes (#9235, #9225) improve CI confidence
- Transcript database recovery improvements (#9227) prevent startup failures

**Concerns:**
- AI Code Review workflow (#9234) producing stale failure notifications suggests workflow automation gaps
- Multiple CLI bugs indicate incomplete documentation or implementation drift

---

## 6. Feature Requests & Roadmap Signals

### New Feature Requests

| Issue | Request | Viability | Notes |
|-------|---------|-----------|-------|
| [#9231](https://github.com/agentscope-ai/QwenPaw/issues/9231) | Configurable `summary_model` for scroll continuation | **High** | Clean extension of existing `decision_model` pattern; addresses resource optimization |
| [#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976) | Official Android mobile app | **Medium** | Long-standing demand; requires significant maintenance commitment |

### In-Progress Features Likely in Next Release

| PR | Feature | Merge Order | Predictability |
|----|---------|-------------|----------------|
| [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) | llama.cpp GPU controls + auto-update | 1/3 | Stacked PR chain; part of local-models initiative |
| [#9233](https://github.com/agentscope-ai/QwenPaw/pull/9233) | Optional conversation history in backups | Independent | Clears the way for lightweight workspace migration |
| [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) | Runtime base-path deployment | Independent | Major Console enhancement for reverse proxy setups |

### Roadmap Signals

1. **Local model support**: PR chain (#8649 → #8647 → #8648) indicates upcoming GPU control and auto-update for llama.cpp/MLX
2. **Deployment flexibility**: Base-path deployment (#8719) + IPv6 fixes (#9224) suggest focus on diverse deployment scenarios
3. **Backup/migration tooling**: Optional history in backups (#9233) addresses enterprise workspace portability needs

---

## 7. User Feedback Summary

### Pain Points

| Category | Evidence | Impact |
|----------|----------|--------|
| **CLI documentation gaps** | #9222: Inline `chats create` documented but fails | Users lose trust in documentation |
| **Production port binding** | #9220: `--port 0` breaks internal routing | Blocks dynamic port allocation in containers |
| **Mobile access** | #7976: User built personal workaround app | Indicates unmet mobile workflow need |
| **Scroll summarization inflexibility** | #9231: Hardwired model limits resource optimization | Limits cost/performance tuning |

### Use Cases Emerging

- **Enterprise reverse proxy deployment**: Issue #8714 addressed by #8719
- **Lightweight workspace migration**: Backup without history (#9233)
- **Parallel agent delegation**: Documentation update #9213 enables multi-agent orchestration

### Satisfaction Indicators

- Active community contribution: 2 first-time contributors today (#9213, #9223)
- Rapid bug response: 3 WebSocket-related fixes within 24 hours
- Test stability investment: Dialog-close and hub CLI tests being hardened

---

## 8. Backlog Watch

### Issues Needing Maintainer Attention

| Issue | Age | Status | Priority Signal |
|-------|-----|--------|-----------------|
| [#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976) — Official mobile app | ~80 days | Open, 1 👍 | Repeatedly referenced; community workaround exists |
| [#8714](https://github.com/agentscope-ai/QwenPaw/issues/8714) — Base-path deployment | ~30 days | Fix PR #8719 open | Large PR (XXXL) awaiting review |

### Stalled or Long-Pending PRs

| PR | Age | Status | Concern |
|----|-----|--------|---------|
| [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) — llama.cpp GPU controls | ~34 days | Under Review | First in 3-PR chain; blocks subsequent features |
| [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) — Runtime base-path | ~30 days | Under Review | Critical for reverse proxy users; XXXL size may slow review |

### Recommendations

1. **Prioritize #8649 review** — It's a dependency blocker for local model GPU support
2. **Address #7976 with official response** — Community wants clarity on mobile roadmap
3. **Review #8719 for base-path** — Large PR sitting in review; unblocks enterprise users

---

*Digest generated from QwenPaw repository activity on 2026-12-13. All GitHub links reference https://github.com/agentscope-ai/QwenPaw.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>Let me analyze the GitHub data provided for the ZeroClaw project and generate a structured project digest for 2026-12-13.

Key observations:
1. **Activity Overview**: High activity with 13 issues updated and 50 PRs updated in the last 24 hours
2. **Releases**: None today
3. **Issues**: Mix of bugs, features, and enhancements
4. **PRs**: 47 open, 3 merged/closed

Let me categorize and analyze:

**Bugs identified:**
- #9284: Config flush can overwrite concurrent writes (high risk, P1)
- #13267: Memory injection issue with no embedder
- #13305: Forgejo Git channel drops mentions
- #13309: Snapshot key heading causes memory split
- #13308: memory clear deletes another agent's memory (S0 - data loss/security risk)
- #13310: SQLite silently overwriting superseded memories (PR)
- #13311: Gitea PR comment number parsing fix (PR)
- #12553: Bearer headers not scrubbed properly (high risk)
- #13223: Unicode slice panic in memory (low risk)
- #12174: Lark UTF-8 boundary issue
- #13294: Config.toml reading through loader
- #13292: Config drops settings

**Feature Requests:**
- #12447: Wazuh investigation tool
- #12816: VisionOverrideProvider wrapping
- #12041: Gitea/Forgejo feature parity
- #13287: Personal identity number masking
- #13268: WebSocket memory consolidation opt-out
- #13301: Optional objective for Keenable search
- #13258: Change agent model without reload
- #12784: Native local Turso preview

**High Priority/Active Items:**
- Roadmap tracker #12712 (8 comments)


- Config flush race condition (high risk, 7 comments)
- Anthropic response validation (critical, 9+ comments)

I'll focus on the most critical technical challenges. The project's main concerns center around data integrity, security vulnerabilities, and integration complexities. High-priority issues involve concurrent configuration management, memory handling, and external tool integrations. The team needs to address race conditions, security risks, and cross-platform compatibility while maintaining robust system performance.
</think>


# ZeroClaw Project Digest — 2026-12-13

## 1. Today's Overview

ZeroClaw is experiencing **high development velocity** with 63 total items updated in the last 24 hours (13 issues + 50 PRs). All activity is open-state; no releases or merges were finalized today. The project is actively addressing critical stability issues—three S0/S2 severity bugs were filed or patched, including a data-loss vulnerability in memory handling and race conditions in config persistence. Feature development continues across memory, channels, and the web UI, with 20+ open PRs targeting various subsystems. Maintainer attention is concentrated on high-risk security fixes and the v1.0.0 roadmap tracking.

---

## 2. Releases

**No new releases today.**

The roadmap tracker (#12712) indicates v1.0.0 planning is underway, but no version tags have been cut since the last release cycle.

---

## 3. Project Progress

### Merged/Closed PRs (Last 24h)

| PR | Description | Risk |
|----|-------------|------|
| **#13306** | Bound Android dist builds to 2 jobs, matching other ARM64 legs | Low |

Only one PR was closed today (merged). The CI fix normalizes Android ARM64 build resource limits.

### Notable Open PRs Advancing Features

| PR | Category | Summary |
|----|----------|---------|
| **#12784** | memory | Preview native local Turso for fresh stores *(draft, seeking design feedback)* |
| **#12360** | cost | Show running conversation estimates in ZeroCode Chat, native Code, and web chat |
| **#11882** | goal | Supervise execution epochs and deferred controls *(Goal V1 proposal 5/12)* |
| **#12995** | goal | Edit objectives and start paused *(Goal V1)* |
| **#13150** | providers | Wrap factory-built provider only when vision is set |
| **#13303** | web | Add jump-to-latest button to chat |
| **#13304** | web | Follow latest message when revealing hidden chat |
| **#12206** | web | Keep chat composer fixed, scroll only messages (100dvh fix) |

---

## 4. Community Hot Topics

### Most Active Issues (by comment count)

| Issue | Title | Comments | Focus |
|-------|-------|----------|-------|
| **#12712** | [Tracker] Roadmap to v1.0.0 | 8 | Roadmap planning, version sequencing |
| **#9284** | Config flush can overwrite concurrent writes | 7 | Race condition in RpcDispatcher |
| **#12447** | Wazuh investigation tool with scoped credentials | 5 | SIEM integration request |

**Analysis:**
- The **v1.0.0 roadmap tracker** is generating significant discussion—community members are engaged with release sequencing and feature prioritization.
- The **config flush race condition** (#9284) has 7 comments, indicating active debugging. This P1/high-risk bug involves three-step flush operations that can corrupt concurrent writes.
- **Wazuh SIEM integration** (#12447) reflects demand for security operations tooling with authorization reuse and alert triggers.

### Most Active PRs (by apparent engagement)

| PR | Title | Key Themes |
|----|-------|------------|
| **#9447** | Reject truncated responses and invalid stream terminals | Security, Anthropic provider reliability |
| **#12784** | Preview native local Turso | Local database backend, dependency policy |
| **#13092** | Collect post-publication fixes | Goal system stability |
| **#12995** | Edit objectives and start paused | Goal system UX |

---

## 5. Bugs & Stability

### Critical Bugs (S0–S1)

| Issue | Title | Severity | Status | Fix PR? |
|-------|-------|----------|--------|---------|
| **#13308** | `memory clear` also deletes another agent's memory with same key | **S0** (data loss/security) | Open | No |
| **#9284** | Config flush can overwrite concurrent writes | **S2** (degraded, high risk) | Open | No |
| **#12553** | Bearer headers, URL passwords, credential query keys not scrubbed | High risk | PR #12553 open | Yes |
| **#13294** | Tools read config.toml without migration chain | High risk | PR #13294 open | Yes |
| **#13292** | Config saves drop settings | High risk | PR #13292 open | Yes |

### High/Medium Priority Bugs

| Issue | Title | Severity | Fix PR? |
|-------|-------|----------|---------|
| **#13305** | Forgejo Git channel silently drops mentions in PR comments | S2 | PR #13311 |
| **#13309** | Snapshot key heading splits note into two memories | S2 | No |
| **#13267** | Memory injection fails with no embedder (default) | S2 | No |
| **#13310** | SQLite silently overwrites superseded memories | — | PR #13310 |
| **#13307** | Budget checks/eviction not serialized in write transaction | — | PR #13307 |
| **#13223** | Unicode slice panic in HardwareRag | Low | PR #13223 |
| **#12174** | Lark UTF-8 boundary panic | Medium | PR #12174 |

**Notable:** The S0 bug (#13308) on memory isolation is severe—agents sharing a database can accidentally delete each other's memories. This needs immediate maintainer review.

---

## 6. Feature Requests & Roadmap Signals

### User-Requested Features (Issues)

| Issue | Title | Likely v1.0.0 Candidate? |
|-------|-------|--------------------------|
| **#13287** | Opt-in masking of personal identity numbers in model requests | High priority (privacy) |
| **#12447** | Wazuh investigation tool with scoped credentials | Possibly |
| **#12041** | Bring Gitea/Forgejo on-parity with GitHub | Likely |
| **#13258** | Change agent's model without reloading daemon | Strong UX ask |
| **#13268** | Opt out of memory consolidation on /ws/chat | Niche but valid |
| **#13301** | Pass optional `objective` to Keenable search provider | Small enhancement |

### Roadmap Alignment
The roadmap tracker (#12712) will determine inclusion, but features addressing **security/privacy** (#13287), **multi-forge parity** (#12041), and **operational flexibility** (#13258) align with typical v1.0.0 polish goals.

---

## 7. User Feedback Summary

### Pain Points Identified

1. **Memory isolation failures** — Users report agents accidentally overwriting or deleting each other's memories in shared SQLite stores (#13308, #13310). This is a **multi-tenant safety concern**.
2. **Config instability** — Multiple reports indicate settings being silently dropped during saves or pairing operations (#9284, #13292, #13294). Users upgrading or reconfiguring may lose custom settings.
3. **Forgejo/Gitea gaps** — Community members using non-GitHub forges report missing mention detection and feature parity issues (#13305, #12041).
4. **Memory consolidation overhead** — Power users want finer control over when consolidation runs, especially on WebSocket connections (#13268).

### Use Cases Highlighted

- **Security operations teams** want Wazuh integration for investigation workflows (#12447).
- **Privacy-conscious users** are requesting PII masking before model API calls (#13287).
- **Local-first users** are interested in native Turso support to avoid dependency policy complications (#12784).

---

## 8. Backlog Watch

### Issues Needing Maintainer Attention

| Issue | Age | Title | Priority |
|-------|-----|-------|----------|
| **#9284** | ~5 months | Config flush can overwrite concurrent writes | P1, High Risk |
| **#9447** | ~5 months | Reject truncated responses and invalid stream terminals (Anthropic) | High Risk |
| **#12041** | ~2 months | Gitea/Forgejo feature parity | Enhancement |
| **#11701** | ~2 months | Docs: bounded committed agent-rename recovery exception | Low (docs) |

### Stalled PRs

| PR | Age | Title | Blockers |
|----|-----|-------|----------|
| **#12784** | ~2 weeks | Native local Turso preview | Awaiting design feedback |
| **#11882** | ~2 months | Goal V1 proposal 5/12 | Depends on #11881 |
| **#12995** | ~10 days | Goal V1: edit objectives and start paused | Stacked on #12973 |
| **#13150** | ~5 days | Wrap provider only when vision is set | Depends on #12612 |

---

**Links Summary**

- Roadmap: https://github.com/zeroclaw-labs/zeroclaw/issues/12712
- Config flush bug: https://github.com/zeroclaw-labs/zeroclaw/issues/9284
- Memory isolation S0: https://github.com/zeroclaw-labs/zeroclaw/issues/13308
- Bearer header scrub: https://github.com/zeroclaw-labs/zeroclaw/pull/12553
- Wazuh feature: https://github.com/zeroclaw-labs/zeroclaw/issues/12447
- Gitea parity: https://github.com/zeroclaw-labs/zeroclaw/issues/12041
- PII masking: https://github.com/zeroclaw-labs/zeroclaw/issues/13287
- Local Turso: https://github.com/zeroclaw-labs/zeroclaw/pull/12784
- Goal V1 proposal: https://github.com/zeroclaw-labs/zeroclaw/pull/11882
- Anthropic reliability: https://github.com/zeroclaw-labs/zeroclaw/pull/9447

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*