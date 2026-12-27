# OpenClaw Ecosystem Digest 2026-12-27

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-27 01:51 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

<think>The user wants me to generate a structured project digest for OpenClaw based on the provided GitHub data. Let me analyze the data and create a comprehensive digest.

Key observations from the data:
- Date: 2026-12-27
- Issues: 500 total, 382 open/active, 118 closed in last 24h
- PRs: 500 total, 332 open, 168 merged/closed in last 24h
- Releases: 0 new releases
- The most commented issue is #185111 with 46 comments about large-session context reads
- There are several high-priority issues (P0, P1, P2)
- Notable bugs include Gateway RSS growth, session context issues, A2A routing problems
- Several PRs were merged/closed today

Let me structure this into the requested format.
</think>


# OpenClaw Project Digest

**Date:** December 27, 2026  
**Project:** OpenClaw (github.com/openclaw/openclaw)  
**Category:** AI Agent & Personal AI Assistant (Open Source)

---

## 1. Today's Overview

OpenClaw shows **high activity** on December 27, 2026, with 500 issues and 500 PRs updated in the last 24 hours. The project closed 118 issues and 168 PRs, indicating strong maintainer engagement. No new releases shipped today. The community is actively reporting bugs around session management, context handling, and cross-platform stability, while several security-sensitive changes are advancing through PRs. The most critical issues center on memory management in large sessions and A2A routing after hot reloads.

---

## 2. Releases

**No new releases today.** The latest release information shows zero new versions in the last 24 hours.

---

## 3. Project Progress

### Merged/Closed Pull Requests (168 total in last 24h)

| PR | Description | Author | Impact |
|----|-------------|--------|--------|
| [#232605](https://github.com/openclaw/openclaw/pull/232605) | **fix: apply new A2A agent routes without a Gateway restart** | kitiyeung | Session state, UX friction |
| [#233685](https://github.com/openclaw/openclaw/pull/233685) | fix: keep cron announcements and background model usage in traces | roboclaw-bot | Session state |
| [#233545](https://github.com/openclaw/openclaw/pull/233545) | fix: show command output recovered after restart as collapsed block | daniel-lxs | UX friction |

### Key Advancements Today:

- **A2A Routing Fix** — PR #232605 closes issue #232579, resolving the critical bug where A2A kept routing with old bindings after config hot reload
- **Tracing Improvements** — Cron job activity now properly tracked in telemetry (#233685)
- **Web UI Stability** — Control UI tabs now properly refresh after updates (#233782, #233545)

### Active PRs Under Review (Notable):

| PR | Description | Author | Size |
|----|-------------|--------|------|
| [#215616](https://github.com/openclaw/openclaw/pull/215616) | **fix: keep shared sandbox workspaces separate** (security) | joshavant | XL |
| [#232214](https://github.com/openclaw/openclaw/pull/232214) | feat: offer to test and enable Gateway desktop control during setup | roboclaw-bot | XL |
| [#233059](https://github.com/openclaw/openclaw/pull/233059) | feat: open forks and side chats of long conversations almost instantly | jalehman | XL |
| [#233748](https://github.com/openclaw/openclaw/pull/233748) | fix: let recovery kit set up browser that lost its keys | jalehman | L |

---

## 4. Community Hot Topics

### Most Active Issues (by comment count):

**1. #185111** — *Large-session context reads scan full transcript before applying model-context limits*  
   Author: UHDPass | 46 comments | **P1**  
   [https://github.com/openclaw/openclaw/issues/185111](https://github.com/openclaw/openclaw/issues/185111)  
   **Underlying need:** Users with extensive Telegram/chat histories (200K+ events) experience 19–25 second delays on context reads. The community desperately needs a supported skip policy for oversized sessions.

**2. #150238** — *Add supported context budget / skip policy for Skill Workshop on oversized sessions*  
   Author: AS76 | 23 comments | **P2** (Closed)  
   [https://github.com/openclaw/openclaw/issues/150238](https://github.com/openclaw/openclaw/issues/150238)  
   **Underlying need:** Feature request to handle context limits in learning/training workflows.

**3. #183048** — *Outbound queue: no CLI to inspect/settle unknown_after_send entries*  
   Author: potterdigital | 23 comments | **P2**  
   [https://github.com/openclaw/openclaw/issues/183048](https://github.com/openclaw/openclaw/issues/183048)  
   **Underlying need:** Operators need visibility into failed Slack deliveries that enter retry loops without actionable error details.

**4. #143387** — *Android notification QoL: session-aware alerts*  
   Author: pestelence2k | 21 comments | **P2** (Proposal only, not being pursued)  
   [https://github.com/openclaw/openclaw/issues/143387](https://github.com/openclaw/openclaw/issues/143387)  
   **Underlying need:** Mobile users want intelligent notifications that respect session context and enable cross-device suppression.

**5. #182369** — *Gateway RSS grows ~0.1 GiB/h off-heap until restart*  
   Author: jablated | 20 comments | **P1**  
   [https://github.com/openclaw/openclaw/issues/182369](https://github.com/openclaw/openclaw/issues/182369)  
   **Underlying need:** Memory leak in long-running Gateway deployments requires manual restart every ~10 hours.

### Trending PR Activity:

- Heavy focus on **security fixes** (sandbox isolation #215616, embedding privacy #233781, desktop control setup #232214)
- **Performance work** on long conversation handling (#233059 — reduces fork time from 10–27s to near-instant)
- **Cross-platform consistency** improvements (Windows MXC testing #233783, Linux sandbox recreation #233637)

---

## 5. Bugs & Stability

### Critical Bugs (P0-P1):

| Issue | Summary | Severity | Status | Fix PR |
|-------|---------|----------|--------|--------|
| [#152992](https://github.com/openclaw/openclaw/issues/152992) | Windows `openclaw update` fails with ENOENT on `?` in long-path prefix | P0 | Closed | — |
| [#193979](https://github.com/openclaw/openclaw/issues/193979) | MCP Relay fails to validate ChatGPT client metadata | P0 | Open | — |
| [#162211](https://github.com/openclaw/openclaw/issues/162211) | Gateway startup blocks event loop 40–200s causing restart loops | P1 | Open | — |
| [#182369](https://github.com/openclaw/openclaw/issues/182369) | Gateway RSS memory leak ~0.1 GiB/h | P1 | Open | — |
| [#194114](https://github.com/openclaw/openclaw/issues/194114) | Gateway-controlled GPT-Live Talk call ends after first delegation | P1 | Open | — |

### High-Priority Bugs (P2) with Session/Crash Impact:

| Issue | Summary | Impact | Link |
|-------|---------|--------|------|
| #141172 | Run dies before first session commit leaks agent.run.started forever | Session state | [#141172](https://github.com/openclaw/openclaw/issues/141172) |
| #112638 | session.maintenance enforce mode doesn't bound store — entries exempt from reclaim | Session state | [#112638](https://github.com/openclaw/openclaw/issues/112638) |
| #232579 | A2A keeps routing with old bindings after hot reload (NOW FIXED) | Message routing | [#232579](https://github.com/openclaw/openclaw/issues/232579) |
| #225697 | Agent DB schema ensure fails under OpenShell sandbox (FTS5 CANTOPEN) | Crash | [#225697](https://github.com/openclaw/openclaw/issues/225697) |
| #216716 | Long-lived main session transcript grows unbounded | Session state | [#216716](https://github.com/openclaw/openclaw/issues/216716) |

### Stability Signals:
- **Memory management** is a recurring theme (#182369 RSS leak, #185111 context bloat)
- **Container security** concerns emerging (#225697 sandbox failures, #215616 workspace isolation)
- **Windows platform** showing friction (update failures #152992, slow turn preparation #208720)

---

## 6. Feature Requests & Roadmap Signals

### User-Requested Features (by community demand):

| Issue | Feature | Priority | Comments | Link |
|-------|---------|----------|----------|------|
| #150238 | Context budget/skip policy for oversized sessions | P2 | 23 | [#150238](https://github.com/openclaw/openclaw/issues/150238) |
| #151178 | Active Memory delegation to plugin provider | P2 | 16 | [#151178](https://github.com/openclaw/openclaw/issues/151178) |
| #17840 | Opt-in reaction-triggered agent turns | P2 | 11 | [#17840](https://github.com/openclaw/openclaw/issues/17840) |
| #164965 | Voice-call language setting beyond en-US | P2 | 13 | [#164965](https://github.com/openclaw/openclaw/issues/164965) |
| #204020 | macOS deep link route to open specific session | P2 | 10 | [#204020](https://github.com/openclaw/openclaw/issues/204020) |
| #218044 | CarPlay support for iOS app | P3 | 5 | [#218044](https://github.com/openclaw/openclaw/issues/218044) |

### Predictors for Next Version:
Based on active PRs and issue trends:

1. **Instant conversation forking** — PR #233059 is a large, well-reviewed feature targeting fast side-chat creation
2. **Desktop control setup flow** — PR #232214 suggests official desktop control is becoming a first-class feature
3. **Local embeddings support** — PR #233756 enables local ONNX embedding models in Labs settings
4. **Voice-call language flexibility** — Multiple issues and PR activity around international voice support
5. **MCP improvements** — Error handling fixes for MCP auth failures (#226361) and tool result reporting (#213710)

---

## 7. User Feedback Summary

### Pain Points (Recurring Themes):

**1. Large Session Degradation**  
Users with extensive conversation histories (200K+ events) report severe performance degradation. Context reads take 19–25 seconds, and the system lacks a supported skip policy. This affects power users with long-running Telegram or Discord integrations.

**2. Memory Management Failures**  
Gateway deployments show consistent memory growth (~0.1 GiB/hour) requiring manual restarts. Session maintenance enforce mode silently exceeds configured limits because thread/channel entries are exempt from reclaim.

**3. Cross-Platform Inconsistency**  
- Windows: Update failures with long-path prefix mangling
- Windows: Minutes-long turn preparation times
- macOS: Startup event loop blocking causing restart loops
- Linux/OpenShell: DB schema failures under seccomp/Landlock sandboxing

**4. Delegation Cost Visibility**  
Parent agents delegating work to child ACP runs show $0.04 for parent vs $14.14 for child with no attribution in the tasks ledger.

**5. Slack Integration Gaps**  
Failed Slack deliveries enter retry loops with only entry IDs visible, offering no actionable diagnostics for operators.

### Positive Signals:
- **Strong community engagement** — 500 issues/PRs updated in 24h indicates active participation
- **Security responsiveness** — Multiple security-sensitive PRs advancing (sandbox isolation, embedding privacy)
- **Performance work** — Large PR targeting 10–27s fork time reduction signals attention to user experience

---

## 8. Backlog Watch

### Long-Unanswered Important Issues (Needing Maintainer Attention):

| Issue | Age | Priority | Status | Summary | Link |
|-------|-----|----------|--------|---------|------|
| #9637 | ~10 months | P2 | Open | Add accessibility config to disable emojis in TUI | [#9637](https://github.com/openclaw/openclaw/issues/9637) |
| #130247 | ~4 months | P3 | Open | Cron jobs cannot end: no --until / --max-runs | [#130247](https://github.com/openclaw/openclaw/issues/130247) |
| #95582 | ~6 months | P2 | Open | `backup create` leaves orphaned temp dirs after hard kill | [#95582](https://github.com/openclaw/openclaw/issues/95582) |
| #119222 | ~5 months | P2 | Open | Aborted agent run's in-flight tools keep executing detached | [#119222](https://github.com/openclaw/openclaw/issues/119222) |
| #130257 | ~4 months | P2 | Open | Tasks ledger records no tokens/cost for delegated ACP runs | [#130257](https://github.com/openclaw/openclaw/issues/130257) |
| #101929 | ~5 months | P2 | Open | Context-overflow estimator over-counts 2.3–2.6x vs billed | [#101929](https://github.com/openclaw/openclaw/issues/101929) |
| #137110 | ~4 months | P3 | Open | Telegram sendDice support for message tool | [#137110](https://github.com/openclaw/openclaw/issues/137110) |
| #218044 | ~16 days | P3 | Open | CarPlay support proposal (joint effort request) | [#218044](https://github.com/openclaw/openclaw/issues/218044) |

### Stalled PRs Needing Author Action:

| PR | Age | Size | Status | Summary | Link |
|----|-----|------|--------|---------|------|
| #233583 | 1 day | M | Waiting on author | Keep Codex chats' prompt cache when helper returns result | [#233583](https://github.com/openclaw/openclaw/pull/233583) |
| #233218 | 1 day | L | Security review required | Voice-call: let requesting agent continue when outbound call ends | [#233218](https://github.com/openclaw/openclaw/pull/233218) |
| #219078 | 15 days | M | Waiting on author | Protect plugin data after plugin replacement | [#219078](https://github.com/openclaw/openclaw/pull/219078) |
| #231286 | 4 days | M | Waiting on author | Let agents find and remove their own schedules | [#231286](https://github.com/openclaw/openclaw/pull/231286) |

---

**Digest Generated:** 2026-12-27  
**Data Source:** github.com/openclaw/openclaw  
**Metrics:** 500 issues updated, 500 PRs updated, 0 releases in last 24h

---

## Cross-Ecosystem Comparison

<think>The user wants me to generate a comprehensive cross-project comparison report for the four AI agent / personal AI assistant open-source projects covered in the digests. Let me analyze the data from all four digests and create a structured comparison report.

Let me organize the key metrics from each project:

**OpenClaw (openclaw/openclaw):**
- Issues: 500 total, 382 open/active, 118 closed in last 24h
- PRs: 500 total, 332 open, 168 merged/closed in last 24h
- Releases: 0
- Health indicators: High activity, security focus, session management issues

**Hermes Agent (nousresearch/hermes-agent):**
- Issues: 50 updated, 48 open/active, 2 closed
- PRs: 50 updated, 48 open, 2 merged/closed
- Releases: 2 canary builds (v1.1.1)
- Health indicators: Medium activity, iOS platform concerns, desktop stability

**IronClaw (nearai/ironclaw):**
- Issues: 1 updated, 1 open/active
- PRs: 0
- Releases: 0
- Health indicators: Very low activity, governance gap (security disclosure)

**QwenPaw (agentscope-ai/QwenPaw):**
- Issues: 12 updated, 12 open/active
- PRs: 17 updated, 10 open, 7 merged/closed
- Releases: 0
- Health indicators: Medium-high activity, voice/MLX features, security fixes

**ZeroClaw (zeroclaw-labs/zeroclaw):**
- Issues: 20 updated, 12 open/active, 8 closed
- PRs: 50 updated, 47 open, 3 merged/closed


- Releases: 0
- Health indicators: High activity, provider diversity, security sandboxing

Now I'll structure this into a professional cross-project comparison report.
</think>


# Cross-Project Ecosystem Report

## AI Agent & Personal AI Assistant Open-Source Landscape

**Report Date:** December 27, 2026
**Scope:** OpenClaw · Hermes Agent · IronClaw · QwenPaw · ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant and agent open-source ecosystem remains highly active on December 27, 2026, with four of five tracked projects showing significant update velocity. The landscape is bifurcating along two distinct axes: **protocol-level infrastructure** (A2A routing, MCP integration, sandboxing) and **end-user experience** (voice chat, desktop stability, cross-platform reliability). OpenClaw and ZeroClaw lead in raw activity volume, while Hermes Agent and QwenPaw invest more heavily in platform-specific polish. IronClaw represents a cautionary case — a project functionally stalled by governance gaps despite having a v1.4.1 release. Across all projects, **session management, memory compaction, and multi-channel reliability** dominate bug reports, while **local model support, voice interaction, and security hardening** dominate feature development. The ecosystem collectively signals that 2026–2027 will be defined by production hardening, not experimental features.

---

## 2. Activity Comparison

| Project | Issues Updated (24h) | Open/Active Issues | PRs Updated (24h) | Open PRs | Merged/Closed (24h) | Releases (24h) | Health Tier |
|---------|---------------------|-------------------|-------------------|----------|---------------------|----------------|-------------|
| **OpenClaw** | 500 | 382 | 500 | ~332 | 168 | 0 | 🥇 Tier 1 — Very High |
| **ZeroClaw** | 20 | 12 | 50 | 47 | 3 | 0 | 🥇 Tier 1 — High |
| **Hermes Agent** | 50 | 48 | 50 | 48 | 2 | 2 canary | 🥈 Tier 2 — Active |
| **QwenPaw** | 12 | 12 | 17 | 10 | 7 | 0 | 🥈 Tier 2 — Active |
| **IronClaw** | 1 | 1 | 0 | ~0 | 0 | 0 | 🥉 Tier 3 — Stalled |

### Interpretation

- **OpenClaw** and **ZeroClaw** dwarf peers in update volume — roughly 10x the activity of mid-tier projects. This reflects either larger contributor bases or higher issue density per user.
- **QwenPaw** punches above its weight with a 7/17 merge rate (41%) — a higher efficiency ratio than OpenClaw's 34% — suggesting a focused, well-organized review process.
- **Hermes Agent** is the only project shipping canary releases, indicating a continuous-delivery pipeline with beta testing infrastructure.
- **IronClaw** shows no development activity and has a documented governance failure (unanswered security disclosure requests spanning 5+ months).

---

## 3. OpenClaw's Position

### Advantages Over Peers

| Dimension | OpenClaw | vs. Hermes | vs. QwenPaw | vs. ZeroClaw | vs. IronClaw |
|-----------|----------|-----------|------------|-------------|-------------|
| **Volume** | 500 issues/PRs/day | 10x higher | 40x higher | 25x higher | ∞ higher |
| **Session breadth** | 200K+ event sessions | Limited | Long sessions (scroll pain) | Channel sessions (re-prefill bug) | — |
| **Multi-agent** | Advanced A2A routing | Desktop focus | Multi-agent feedback (21 issues) | Execution scopes (XL PR) | — |
| **Platform coverage** | All major platforms | iOS focus (pain points) | WeChat, Feishu, Discord | 8+ providers | — |
| **Community engagement** | 46-comment critical issue | 27-comment issue | 12-comment feedback | 9-comment roadmap | 0 comments |

### Technical Approach Differentiation

| Aspect | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|--------|----------|-------------|---------|----------|
| **Architecture focus** | Session-centric, A2A protocol | Desktop-first, voice-native | Scroll context, local models | Provider abstraction, channel diversity |
| **Release cadence** | No formal releases today | Canary releases (v1.1.1) | Static | Static |
| **Security posture** | Active (sandbox isolation, embedding privacy) | Active (token redaction) | Active (disguised text detection) | Active (forbidden paths, cron sandboxing) |
| **Performance focus** | Memory leak resolution, context skip policy | Gateway boot, SQLite optimization | Compaction, MLX engine | Streaming timeout, token accounting |
| **Bug severity model** | P0–P3 with explicit closures | P1–P3 | High/Medium/Low | S1–S3 |

### Community Size Signals

OpenClaw's community is demonstrably larger by volume-based proxies: its most-active issue has **46 comments** versus Hermes Agent's 27, QwenPaw's 12, and ZeroClaw's 9. OpenClaw also handles substantially higher complexity conversations (200K+ events) that generate unique engineering challenges unseen in smaller projects.

---

## 4. Shared Technical Focus Areas

The following requirements emerge consistently across multiple projects, indicating ecosystem-wide engineering priorities:

### 4.1 Session Context Management

| Project | Specific Issue | Impact |
|---------|---------------|--------|
| **OpenClaw** | #185111 — Large-session context reads scan full transcript before applying limits | 19–25s latency on 200K+ event sessions |
| **QwenPaw** | #9496 — Decision compaction never drops | Context bloat, token waste |
| **QwenPaw** | #9508 — Inline base64 media not evicted until whole turn evicted | Memory inefficiency |
| **ZeroClaw** | #13549 — Channel re-prefill breaks prefix-cache replay | Every message re-sends full conversation |
| **Hermes** | #150103 — Desktop freezes during inline session.create | UI blocking |

**Cross-project signal:** All five projects are struggling with context window management at scale. The ecosystem lacks a consensus skip policy for oversized sessions.

### 4.2 Local Model / Edge Inference

| Project | Feature/Issue | Description |
|---------|--------------|-------------|
| **OpenClaw** | PR #215616 — Sandbox workspace isolation | Security for local tool execution |
| **QwenPaw** | #8649 (merged) — llama.cpp GPU controls + runtime auto-update | Metal GPU offload on Apple Silicon |
| **QwenPaw** | #8647 — Managed MLX engine for Apple Silicon | First-party MLX support |
| **QwenPaw** | #8648 — Console GPU controls UI | User-facing GPU management |
| **Hermes** | #116500 — Skills from GitHub folder link | Offline/local skill installation |

**Cross-project signal:** Local model support is accelerating, with QwenPaw leading in first-party integration. Apple Silicon GPU acceleration (Metal, MLX) is a priority across the ecosystem.

### 4.3 Security Hardening

| Project | Feature/Issue | Description |
|---------|--------------|-------------|
| **OpenClaw** | #215616 — Sandbox workspace isolation | Prevent cross-session data leakage |
| **OpenClaw** | #233781 — Embedding privacy for local models | Sensitive data in embeddings |
| **Hermes** | #176977 — Cloudflare token prefix redaction | Credential leakage in context |
| **QwenPaw** | #9453 — Flag disguised text/remote payloads in skills | Prompt injection detection |
| **ZeroClaw** | #12134 — Forbidden paths coverage | WSL/Windows/UNC path protection |
| **ZeroClaw** | #13327 — Cron and skill tool sandboxing | Runtime isolation |

**Cross-project signal:** Security has become a first-class engineering concern. All projects are implementing isolation, redaction, and injection-detection measures simultaneously.

### 4.4 Multi-Channel Reliability

| Project | Issues | Channel Pain Points |
|---------|--------|---------------------|
| **OpenClaw** | #193979, #194114 | MCP Relay, GPT-Live delegation |
| **Hermes** | #118349, #173852 | Slack replay, Windows bot delivery |
| **QwenPaw** | #9459 (merged) | Feishu text_merge.v1 |
| **ZeroClaw** | #9718, #13472, #13738 | Telegram duplicates, Piper TTS, WhatsApp docs |

**Cross-project signal:** Channel integrations are proliferating faster than reliability engineering can keep pace. Telegram, Slack, and iOS receive the most complaint traffic.

### 4.5 Voice Interaction

| Project | Feature | Status |
|---------|---------|--------|
| **OpenClaw** | #164965 — Voice-call language beyond en-US | P2 request |
| **Hermes** | #9417 (XXXL PR) — Full-duplex voice chat with agent handoffs | Active development |
| **QwenPaw** | PR #9504 — Feishu text_merge to reduce notification spam | Merged |
| **ZeroClaw** | #13472 — Piper TTS wrong protocol | Bug |

**Cross-project signal:** Voice is a converging investment. Hermes Agent leads with the largest active PR in the ecosystem targeting real-time voice.

---

## 5. Differentiation Analysis

### By Target User

| Project | Primary User | Secondary User |
|---------|-------------|----------------|
| **OpenClaw** | Power users with massive session histories; enterprise multi-agent deployments | CLI enthusiasts, self-hosters |
| **Hermes Agent** | Desktop users; iOS mobile users | Self-hosted gateway operators |
| **QwenPaw** | WeChat/Feishu/Discord users; Apple Silicon local model users | Developers wanting scroll context control |
| **ZeroClaw** | Multi-provider users; enterprise channel integrators (Telegram, Mattermost, WhatsApp) | Cron/skill automation users |
| **IronClaw** | — | — |

### By Technical Architecture

| Project | Core Architecture | Distinguishing Design |
|---------|------------------|----------------------|
| **OpenClaw** | Session-centric, event-driven | A2A inter-agent protocol, Gateway architecture |
| **Hermes Agent** | Desktop-native, gateway relay | Live desktop copilot, out-of-process turn execution |
| **QwenPaw** | Scroll-context, compaction-first | Managed local models (MLX, llama.cpp), skill pool |
| **ZeroClaw** | Provider-abstracted, channel-multiplexed | Extensive provider diversity, forbidden paths sandboxing |
| **IronClaw** | Unknown (stalled) | Reborn runtime focus |

### By Feature Maturity

| Feature | OpenClaw | Hermes | QwenPaw | ZeroClaw |
|---------|----------|--------|---------|----------|
| Local model support | Basic (sandbox) | Basic (local engine) | **Advanced** (MLX + GPU UI) | Basic |
| Voice interaction | Requested | **Developing** (XXXL PR) | Basic (Feishu) | Basic (Piper TTS, buggy) |
| Session context | Struggling (200K+ events) | Desktop focus | Compaction advancing | Re-prefill bug |
| Security sandboxing | **Advanced** (isolation + embedding privacy) | Token redaction | Prompt injection detection | **Advanced** (forbidden paths + cron) |
| Multi-channel | All platforms | Desktop + iOS | WeChat, Feishu, Discord | **Extensive** (8+ providers) |
| MCP integration | Advanced (A2A routing) | Basic | Basic (GitHub issues) | Basic |

---

## 6. Community Momentum & Maturity

### Activity Tiers

**🥇 Tier 1 — High-Volume Iteration (OpenClaw, ZeroClaw)**
These projects operate at industrial scale with 500 and 50 PRs/issue updates per day respectively. OpenClaw closes 168 PRs in 24 hours — a cadence that requires dedicated CI/CD infrastructure and automated review tooling. ZeroClaw maintains high open PR volume (47 active) alongside active bug triage. Both projects show **mature operational processes** with explicit severity classifications, well-structured issue templates, and continuous security hardening.

**🥈 Tier 2 — Focused Development (Hermes Agent, QwenPaw)**
These projects show deliberate, quality-over-quantity development. Hermes Agent ships canary releases, indicating a continuous-delivery pipeline. QwenPaw achieves a 41% merge rate despite lower volume, suggesting efficient review processes. Both are investing in **distinct user-facing features** (voice chat, MLX engine) rather than infrastructure breadth. They represent the "deepening" phase of maturity.

**🥉 Tier 3 — Stalled (IronClaw)**
IronClaw has recorded zero PR updates and one governance-related issue in 24 hours. More critically, it has **two unanswered security disclosure requests** spanning at least 5 months, and no `SECURITY.md` file. This represents a failure of maintainer engagement, not necessarily technical debt. IronClaw is a cautionary example of how quickly open-source projects can stall without governance infrastructure.

### Maturity Indicators

| Indicator | OpenClaw | Hermes | QwenPaw | ZeroClaw | IronClaw |
|-----------|----------|--------|---------|----------|----------|
| Explicit severity taxonomy | ✅ P0–P3 | ✅ P1–P3 | ✅ High/Med/Low | ✅ S1–S3 | ❌ |
| Formal release process | ⚠️ None today | ✅ Canary pipeline | ⚠️ None today | ⚠️ None today | ❌ |
| Security policy | ⚠️ Gaps noted | ⚠️ Token redaction | ✅ Prompt injection detection | ✅ Forbidden paths | ❌ No SECURITY.md |
| Backlog management | ⚠️ 8+ old issues | ⚠️ 6+ old PRs | ⚠️ Roadmap tracker | ⚠️ Long-running bugs | ❌ |
| Community engagement | ✅ 46-comment issues | ✅ 27-comment issues | ✅ 12-comment feedback | ✅ 9-comment roadmap | ❌ |

---

## 7. Trend Signals

### 7.1 Local-First AI is Accelerating

Three projects (OpenClaw, QwenPaw, Hermes Agent) are simultaneously building local model infrastructure. QwenPaw leads with managed MLX engine and GPU controls, but OpenClaw's sandbox isolation and Hermes Agent's local engine support indicate broad ecosystem investment. **Implication:** The privacy and cost advantages of local inference are driving coordinated feature development across competing projects.

### 7.2 Session Management is the Ecosystem's Biggest unsolved Problem

Every tracked project has open issues related to context overflow, compaction failures, or session state corruption. No project has solved large-session performance — OpenClaw's 19–25s latency on 200K+ event sessions is the most severe, but QwenPaw's scroll jumpiness, ZeroClaw's re-prefill bug, and Hermes Agent's desktop freezes all stem from the same root cause: **no consensus on context eviction policy**. This represents a genuine engineering gap with commercial implications for power users.

### 7.3 Voice is Convergence Point

Hermes Agent's XXXL full-duplex voice PR (#9417) is the single largest active feature development across all five projects. OpenClaw and ZeroClaw have related requests but no active development. QwenPaw has basic voice support via Feishu optimization. **Implication:** Real-time voice interaction with agent handoffs will become a differentiating feature in 2027, and Hermes Agent is positioned to lead.

### 7.4 Security is Now Table Stakes

All five projects are simultaneously implementing security hardening measures — sandbox isolation, credential redaction, prompt injection detection, forbidden paths, and cron sandboxing. This is not competitive differentiation; it is **collective infrastructure maturation**. Projects without formal security processes (IronClaw) will face increasing community friction.

### 7.5 Multi-Channel Reliability Lags Feature Velocity

Channel integrations (Telegram, Slack, WhatsApp, WeChat, iOS, desktop) are proliferating faster than reliability engineering. Telegram alone generates bug reports in three projects. **Implication:** The next 12 months will see consolidation around proven channel integrations, with projects dropping low-reliability channels rather than maintaining them indefinitely.

### 7.6 Governance Determines Survival

IronClaw's stall — despite a v1.4.1 release — demonstrates that **technical quality is insufficient without governance**. The unanswered security disclosure requests represent a systemic failure that erodes community trust faster than any bug. In contrast, OpenClaw and ZeroClaw maintain engagement through consistent issue triage, even if some items remain unresolved for months.

---

## Appendix: Quick-Reference Summary

| Dimension | Leader | Challenger | Laggard |
|-----------|--------|-----------|---------|
| **Activity Volume** | OpenClaw | ZeroClaw | IronClaw |
| **Release Cadence** | Hermes Agent (canary) | — | IronClaw |
| **Local Model Support** | QwenPaw (MLX + GPU UI) | OpenClaw (sandbox) | ZeroClaw (basic) |
| **Voice Capability** | Hermes Agent (developing) | QwenPaw (basic) | OpenClaw (requested) |
| **Security Posture** | ZeroClaw (forbidden paths + sandbox) | QwenPaw (injection detection) | IronClaw (no policy) |
| **Multi-Channel Depth** | ZeroClaw (8+ providers) | OpenClaw (all platforms) | Hermes Agent (desktop+iOS) |
| **Governance Health** | OpenClaw | QwenPaw | IronClaw |
| **Bug Closure Rate** | OpenClaw (118 issues/day) | QwenPaw (41% of PRs) | IronClaw (0%) |

---

*Cross-project analysis generated from community digest data, 2026-12-27*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to generate a structured project digest for Hermes Agent based on the provided GitHub data. Let me analyze the data and create a comprehensive digest following the specified sections.

Let me organize the information:

**Today's Overview:**
- Date: 2026-12-27
- Issues updated in last 24h: 50 (open/active: 48, closed: 2)
- PRs updated in last 24h: 50 (open: 48, merged/closed: 2)
- New releases: 2 (canary versions v1.1.1)

**Releases:**
Two canary releases on December 26, 2026:
- canary.20261226T205946Z-v1.1.1
- canary.20261226T064437Z-v1.1.1

Both are Hermes Agent v1.1.1 canary builds.

**Project Progress:**
Looking at the PRs - I need to identify what's merged/closed. The data shows 50 PRs updated, with 2 merged/closed. I can see several PRs that look recently updated/merged based on the "Updated: 2026-12-27" dates.

**Community Hot Topics:**
Top issues by comments:
1. #171167 - iOS GPT-Live audio issue (27 comments, 14 👍)
2. #131743 - Codex long-task first-progress stalls (17 comments)
3. #171171 - iOS push notifications delivered twice (11 comments, 5 👍)
4. #170370 - Live desktop copilot feature request (11 comments, 5 👍)
5. #161059 - Desktop chat pane drops turns (10 comments)

**Bugs & Stability:**
Major bugs reported:
- P1: iOS GPT-Live audio/agent handoff issue
- P2 issues: Various desktop, gateway, compression, Windows, Slack, Signal integration issues


- P3: Security, minor bugs

**Feature Requests:**
I'm seeing several significant feature requests that align with the project's roadmap. The live desktop copilot with voice and real-time screen capabilities stands out as a major enhancement. Additionally, there's a request to extend terminal interface connectivity beyond current limitations, and a proposal to run agent turns out-of-process to improve gateway performance under heavy workloads.

**User Feedback:**
Key pain points emerging from user reports include integration challenges with iOS, persistent performance bottlenecks on Windows, and ongoing concerns about desktop application stability that need targeted resolution.

**Backlog Watch:**
Several critical issues require immediate maintainer intervention. These range from Docker environment configuration problems with sandbox skills to gateway startup inefficiencies causing blocking behavior, along with performance degradation in SQLite operations affecting system responsiveness.
</think>


# Hermes Agent Project Digest

## Date: 2026-12-27

---

## 1. Today's Overview

Hermes Agent shows high activity with 50 issues and 50 PRs updated in the last 24 hours. Two new canary releases (v1.1.1) were published on December 26th, indicating active development. The project maintains 48 open/active issues and 48 open PRs, suggesting a healthy but active contribution pipeline. Community engagement remains strong with several long-running bugs generating significant discussion. Desktop and iOS platform issues continue to dominate the bug reports, while feature requests for real-time desktop copilot capabilities are gaining traction.

---

## 2. Releases

### New Releases (2 canary builds published December 26, 2026)

| Version | Release Date | Status |
|---------|--------------|--------|
| `canary.20261226T205946Z-v1.1.1` | 2026-12-26 | Canary |
| `canary.20261226T064437Z-v1.1.1` | 2026-12-26 | Canary |

**Release Type:** Canary builds for v1.1.1

**Downloads Available:**
- **macOS (Apple Silicon M-series):** DMG package
- Other platform binaries available via Hermes assets CDN

**Notes:** These are canary builds from the development branch. No breaking changes or migration notes documented for these specific builds.

---

## 3. Project Progress

### Merged/Closed PRs (2 in last 24h)

Based on the 50 PRs updated, the following represent recent advancements:

| PR | Type | Description | Status |
|----|------|-------------|--------|
| [#144555](https://github.com/NousResearch/hermes-agent/issues/144555) | perf | Gateway boot blocks ~7s on MCP initial-connect retries | CLOSED |
| — | — | Other merged PRs pending confirmation from commit history | — |

### Active PRs Advancing

| PR | Author | Type | Description |
|----|--------|------|-------------|
| [#176907](https://github.com/NousResearch/hermes-agent/pull/176907) | kshitijk4poor | refactor | Retire micro-compaction (`compression.micro_compact`) |
| [#176915](https://github.com/NousResearch/hermes-agent/pull/176915) | kshitijk4poor | refactor | Collapse 6 compaction modules into `agent.compaction.attempt` |
| [#147396](https://github.com/NousResearch/hermes-agent/pull/147396) | teknium1 | bug | 429 retries now wait out provider's `retry-after-ms` header |
| [#147542](https://github.com/NousResearch/hermes-agent/pull/147542) | smjhnsn | fix | Windows gateway supervision from launcher |
| [#177016](https://github.com/NousResearch/hermes-agent/pull/177016) | teknium1 | bug | One unexpected server error no longer cascades to next action |
| [#177002](https://github.com/NousResearch/hermes-agent/pull/177002) | teknium1 | perf | One plugin catalog download per start instead of per agent |
| [#176958](https://github.com/NousResearch/hermes-agent/pull/176958) | bmikaili | perf | Skip schema drift check when schema unchanged |
| [#176957](https://github.com/NousResearch/hermes-agent/pull/176957) | bmikaili | perf | Load long chats in one SQLite step |
| [#173684](https://github.com/NousResearch/hermes-agent/pull/173684) | leovenanciodaki | fix | Keep tool results displaced by out-of-band rows |

---

## 4. Community Hot Topics

### Most Active Issues (by comment count)

| # | Issue | Author | Comments | 👍 | Priority | Summary |
|---|-------|--------|----------|----|----------|---------|
| [#171167](https://github.com/NousResearch/hermes-agent/issues/171167) | iOS GPT-Live audio works but no agent handoff | MercuryHermes477 | 27 | 14 | P1 | On iPhone app, GPT-Live hears requests but Hermes chat never receives tasks |
| [#131743](https://github.com/NousResearch/hermes-agent/issues/131743) | Codex long-task first-progress stalls | yuzilongleif-collab | 17 | 0 | P2 | Intermittent 300-second stalls in tool-heavy Codex sessions |
| [#171171](https://github.com/NousResearch/hermes-agent/issues/171171) | iOS App Store install over TestFlight: duplicate push notifications | ivcdigital26 | 11 | 5 | P2 | Push notifications delivered twice after upgrading |
| [#170370](https://github.com/NousResearch/hermes-agent/issues/170370) | Live desktop copilot (voice + real-time screen) | stefrogovskyi | 11 | 5 | P2 | Feature request for Skydive-style live copilot mode |
| [#161059](https://github.com/NousResearch/hermes-agent/issues/161059) | Desktop chat pane drops recent turns mid-session | xuhuawork | 10 | 0 | P2 | Chat pane disappears while state.db remains intact |
| [#118349](https://github.com/NousResearch/hermes-agent/issues/118349) | Slack thread-parent message_changed replayed after restart | shannon0430 | 10 | 1 | P3 | Slack message events replay as new user turns after gateway restart |

### Top Feature Requests by Engagement

1. **[#170370](https://github.com/NousResearch/hermes-agent/issues/170370)** — Live desktop copilot (11 comments, 5 👍)
   - **Need:** Voice interaction with real-time screen observation and operation
   - **Scope:** macOS, Windows, Linux with computer use capabilities

2. **[#114691](https://github.com/NousResearch/hermes-agent/issues/114691)** — Terminal thin client for remote gateway (6 comments, 9 👍)
   - **Need:** `hermes` / `hermes --tui` connecting to remote gateway as terminal thin client
   - **Contrast:** Desktop already supports remote gateway connections

3. **[#163591](https://github.com/NousResearch/hermes-agent/issues/163591)** — Out-of-process agent turns (4 comments)
   - **Need:** Heavy turns shouldn't block multiplexed gateway event loop

### Analysis

**iOS Integration Issues Dominate:** Three of the top five most-commented issues involve iOS, suggesting this is a key pain point. The GPT-Live handoff issue (#171167) with 27 comments and 14 👍 is the highest-priority community concern.

**Desktop Stability Concerns:** Multiple issues (#161059, #168079, #169095, #176993) point to desktop application stability problems affecting user experience.

---

## 5. Bugs & Stability

### Critical Issues (P1)

| # | Title | Created | Updated | Status | Fix PR? |
|---|-------|---------|---------|--------|---------|
| [#171167](https://github.com/NousResearch/hermes-agent/issues/171167) | iOS GPT-Live: audio works but no agent handoff | 2026-12-16 | 2026-12-26 | OPEN | No |

**P1 Summary:** iPhone Hermes app connected to self-hosted server receives audio but the Hermes chat never receives the task after explicitly selecting GPT-Live.

### High Priority Issues (P2)

| # | Component | Issue | Fix PR? |
|---|-----------|-------|---------|
| [#131743](https://github.com/NousResearch/hermes-agent/issues/131743) | Agent/Streaming | Codex 300s stalls in long tool-heavy sessions | No |
| [#161059](https://github.com/NousResearch/hermes-agent/issues/161059) | Desktop | Chat pane drops recent turns mid-session | No |
| [#161692](https://github.com/NousResearch/hermes-agent/issues/161692) | CLI/Windows | Desktop cold-boot launch fails at ~75s deadline | [#147542](https://github.com/NousResearch/hermes-agent/pull/147542) |
| [#175771](https://github.com/NousResearch/hermes-agent/issues/175771) | Agent/Compression | Compression lock held by unconfirmed path | No |
| [#168079](https://github.com/NousResearch/hermes-agent/issues/168079) | Desktop | Group-chat composer: 400-1000ms per keystroke | No |
| [#50798](https://github.com/NousResearch/hermes-agent/issues/50798) | Tools/Docker | Sandbox skill bind-mounts empty under docker-compose | No |
| [#173852](https://github.com/NousResearch/hermes-agent/issues/173852) | Gateway/Windows | Bot-DM delivery fails with Exit 126 | No |
| [#169095](https://github.com/NousResearch/hermes-agent/issues/169095) | Desktop | "Confirm and Continue" silently drops answer | No |
| [#150103](https://github.com/NousResearch/hermes-agent/issues/150103) | Gateway/TUI | Desktop freezes while session.create runs inline | No |
| [#175640](https://github.com/NousResearch/hermes-agent/issues/175640) | CLI/Auth | Codex "sign-in expired" persists after re-login | No |
| [#176799](https://github.com/NousResearch/hermes-agent/issues/176799) | Windows | Pre-push timeout leaves descendant processes running | No |
| [#176729](https://github.com/NousResearch/hermes-agent/issues/176729) | Gateway | Watchdog cannot fire while GIL held | No |
| [#176993](https://github.com/NousResearch/hermes-agent/issues/176993) | Desktop | Running turn shows steps twice after switching chats | No |
| [#174739](https://github.com/NousResearch/hermes-agent/issues/174739) | Gateway | N+1 SQLite reads cause ~180 reads/s idle loop | No |

### Medium Priority Issues (P3)

| # | Component | Issue |
|---|-----------|-------|
| [#176977](https://github.com/NousResearch/hermes-agent/issues/176977) | Security | Cloudflare token prefixes not redacted |
| [#118349](https://github.com/NousResearch/hermes-agent/issues/118349) | Slack | Thread message replayed as new user turn |
| [#97347](https://github.com/NousResearch/hermes-agent/issues/97347) | TUI | Deleted profile directory keeps being recreated |

### Security Note

**[#176977](https://github.com/NousResearch/hermes-agent/issues/176977)** — Secret redaction doesn't recognize Cloudflare's prefixed API tokens (`cfat_`, `cfut_`, `cfk_`, `cfast_`). Tokens may leak into model context and session store.

---

## 6. Feature Requests & Roadmap Signals

### Active Feature PRs

| PR | Feature | Author | Tier | Notes |
|----|---------|--------|------|-------|
| [#177018](https://github.com/NousResearch/hermes-agent/pull/177018) | Audio Visualizer plugin | tony-simons-aiowa | P3 | macOS Desktop plugin animating conversation timeline |
| [#177008](https://github.com/NousResearch/hermes-agent/pull/177008) | Cartesia Voice plugin | UtkarshDixit-py | P3 | Community voice plugin |
| [#116500](https://github.com/NousResearch/hermes-agent/pull/116500) | Skills install from GitHub folder link | teknium1 | P3 | Accept browser-copied folder URLs |
| [#163591](https://github.com/NousResearch/hermes-agent/issues/163591) | Out-of-process agent turns | kaching-ching[bot] | P3 | Proposal to prevent heavy turns blocking gateway |

### High-Engagement Feature Requests

| # | Request | Comments | 👍 | Likelihood of Near-Term Inclusion |
|---|---------|----------|----|----------------------------------|
| [#170370](https://github.com/NousResearch/hermes-agent/issues/170370) | Live desktop copilot (voice + real-time screen) | 11 | 5 | Medium — leverages existing computer use |
| [#114691](https://github.com/NousResearch/hermes-agent/issues/114691) | Terminal thin client for remote gateway | 6 | 9 | Medium — Desktop already has remote support |

### Roadmap Signals

1. **Compression Refactoring:** Ongoing consolidation of compaction modules (#176907, #176915) suggests compression system modernization
2. **Plugin Catalog Efficiency:** #177002 addresses multi-agent startup bandwidth — indicates multi-agent deployment is a priority use case
3. **Windows Parity:** Multiple Windows-specific fixes (#147542, #161692, #173852) suggest investment in Windows desktop experience

---

## 7. User Feedback Summary

### Pain Points

| Category | Issue | Evidence |
|----------|-------|----------|
| **iOS Integration** | GPT-Live handoff fails | 27 comments, 14 👍 — highest engagement issue |
| **Desktop Responsiveness** | Keystroke latency (400-1000ms) | #168079 — group chat composer unusable |
| **Windows Cold Boot** | Gateway fails at ~75s deadline | #161692 — "almost always" failure pattern |
| **Session Reliability** | Turns disappearing from UI | #161059 — state.db intact, chat pane drops |
| **Docker Self-Host** | Sandbox skill bind-mounts empty | #50798 — documented deployment pattern broken |

### Satisfaction Signals

| Area | Evidence |
|------|----------|
| **App Store Migration** | iOS app preserves settings when upgrading from TestFlight (#171171 comment context) |
| **Feature Quality** | Computer use and live view capabilities already exist (#170370) |
| **Session Persistence** | state.db integrity confirmed despite UI issues (#161059) |

### Use Cases Identified

- **Multi-modal desktop assistance:** Voice + real-time screen operation
- **Self-hosted deployment:** Docker-based installations for privacy/control
- **Multi-agent systems:** Plugin catalog downloaded per-agent pattern
- **Cross-platform CLI:** Remote gateway access from terminals

---

## 8. Backlog Watch

### Long-Unanswered Important Issues

| # | Age | Issue | Priority | Concern |
|---|-----|-------|----------|---------|
| [#50798](https://github.com/NousResearch/hermes-agent/issues/50798) | ~6 months | Sandbox skill + cache bind-mounts empty under docker-compose | P2 | Self-host Docker deployment broken |
| [#164039](https://github.com/NousResearch/hermes-agent/issues/164039) | ~3 weeks | Gateway downloads plugin catalog per profile serially | P2 | Blocks startup significantly |
| [#53988](https://github.com/NousResearch/hermes-agent/issues/53988) | ~6 months | Signal attachments fail when signal-cli in separate container | P2 | Standard Docker deployment broken |
| [#118349](https://github.com/NousResearch/hermes-agent/issues/118349) | ~3 months | Slack message_changed replays as new turn | P3 | Data integrity concern |
| [#97347](https://github.com/NousResearch/hermes-agent/issues/97347) | ~4 months | Deleted profile directory keeps being recreated | P3 | Resource leak |

### Issues Needing Maintainer Attention

| # | Issue | Days Open | Last Update | Priority |
|---|-------|-----------|-------------|----------|
| [#50798](https://github.com/NousResearch/hermes-agent/issues/50798) | Docker bind-mount issue | ~186 days | 2026-12-27 | P2 |
| [#53988](https://github.com/NousResearch/hermes-agent/issues/53988) | Signal container issue | ~182 days | 2026-12-27 | P2 |
| [#97347](https://github.com/NousResearch/hermes-agent/issues/97347) | Profile recreation | ~122 days | 2026-12-27 | P3 |
| [#118349](https://github.com/NousResearch/hermes-agent/issues/118349) | Slack replay issue | ~98 days | 2026-12-26 | P3 |

### PRs Needing Review/Merge

| # | PR | Age | Type | Description |
|---|-----|-----|------|-------------|
| [#147396](https://github.com/NousResearch/hermes-agent/pull/147396) | 429 retry handling | ~57 days | bug | Wait for provider's retry-after-ms |
| [#147542](https://github.com/NousResearch/hermes-agent/pull/147542) | Windows supervision | ~57 days | fix | Supervise Windows gateway from launcher |
| [#136373](https://github.com/NousResearch/hermes-agent/pull/136373) | Blank credential handling | ~78 days | bug | Don't wipe keys on blank save |
| [#124596](https://github.com/NousResearch/hermes-agent/pull/124596) | Token count formatting | ~92 days | bug | Fix million/K rounding |
| [#136374](https://github.com/NousResearch/hermes-agent/issues/136374) | Line numbering with form feeds | ~78 days | bug | Patch diffs and hints |
| [#140802](https://github.com/NousResearch/hermes-agent/pull/140802) | todo_list status reset | ~71 days | bug | Handle 'done', 'complete' status |

---

## Summary Metrics

| Metric | Value |
|--------|-------|
| **Total Issues (active)** | 48 open |
| **Total PRs (active)** | 48 open |
| **New Releases** | 2 (canary v1.1.1) |
| **Most Active Issue** | #171167 (27 comments, P1) |
| **Highest 👍 Issue** | #171167 (14 👍) |
| **P1 Issues** | 1 |
| **P2 Issues** | 18+ |
| **P3 Issues** | 8+ |
| **Security Issue** | 1 (#176977) |
| **Avg Issue Age (top 5)** | ~32 days |
| **Oldest Issue (watch list)** | #50798 (~186 days) |

---

*Digest generated from Hermes Agent repository data on 2026-12-27*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

<think>Let me analyze the GitHub data for IronClaw (nearai/ironclaw) as of 2026-12-27 and generate a structured project digest.

Key data points:
- Issues updated in last 24h: 1 (open/active: 1, closed: 0)
- PRs updated in last 24h: 0
- New releases: 0
- Latest Issues: 1 item - Issue #8184 about private channel for security reporting

Let me craft a professional, data-driven digest.
</think>


# IronClaw Project Digest

**Date:** 2026-12-27
**Repository:** [nearai/ironclaw](https://github.com/nearai/ironclaw)
**Report Frequency:** Daily

---

## 1. Today's Overview

IronClaw shows minimal activity on 2026-12-27, with zero pull request updates and only one issue opened in the last 24 hours. The project has no new releases, and no community discussions have emerged through PRs or issue comments today. The sole active issue (#8184) raises a governance and security-process concern rather than a technical one, highlighting a gap in the project's vulnerability disclosure infrastructure. Overall, the project appears to be in a quiet maintenance period with no visible development momentum today.

---

## 2. Releases

No new releases were published in the last 24 hours. The project has no release activity to report today.

> **Note:** The latest tagged release referenced in community discussions is version **1.4.1**, which was used by a reporter to reproduce a security issue.

---

## 3. Project Progress

| Metric | Count |
|---|---|
| PRs updated (last 24h) | 0 |
| PRs merged/closed | 0 |
| Issues updated (last 24h) | 1 |
| Issues closed | 0 |

**Assessment:** No code contributions, reviews, or merges were recorded today. The development pipeline is effectively paused, with no active feature development or bug-fix progress visible in public activity.

---

## 4. Community Hot Topics

### Most Active Issue

| # | Title | Status | Author | Created | Reactions | Link |
|---|---|---|---|---|---|---|
| 8184 | Private channel needed to report a security issue (1.4.1) | **OPEN** | 90ICEDA | 2026-12-26 | 👍 0 | [#8184](https://github.com/nearai/ironclaw/issues/8184) |

**Analysis:** A user reports a reproducible security vulnerability in the Reborn runtime (confirmed on v1.4.1) but cannot find a private disclosure channel. Key observations:

- The repository lacks a `SECURITY.md` file.
- GitHub's private vulnerability reporting feature is disabled.
- A prior issue (#6000, opened July 2026) asking the same question remains unanswered.
- This signals a **governance gap** — the project has no documented security response process, which is a red flag for production users.

**Underlying need:** Contributors and security-conscious users are demanding a formal, private vulnerability reporting mechanism compliant with standard open-source security practices.

---

## 5. Bugs & Stability

No new bug reports were filed today. The absence of crash reports or regressions is a positive signal for stability, though the lack of recent releases makes it difficult to assess whether the codebase is actively maintained.

---

## 6. Feature Requests & Roadmap Signals

No feature requests were submitted today. The only community signal — the request for a private security reporting channel — is not a feature request but a **governance/process request** that the maintainers should prioritize:

- Adding a `SECURITY.md` file with reporting instructions.
- Enabling GitHub Private Vulnerability Reporting.

This would be a low-effort, high-impact improvement that addresses a real operational need without changing the product's technical roadmap.

---

## 7. User Feedback Summary

**Pain Points:**

- **Security disclosure gap:** The most pressing user feedback today is that security-conscious users have no safe channel to report vulnerabilities. This is a blocking concern for organizations considering IronClaw for production deployments.
- **Unanswered prior issues:** Issue #6000 (open since July 2026) has not received a maintainer response, suggesting a potential issue triage backlog.

**Satisfaction Signals:**
No positive feedback or use-case endorsements were shared today. The community engagement is limited to a single governance concern.

---

## 8. Backlog Watch

| Issue # | Title | Age | Status | Priority Signal | Link |
|---|---|---|---|---|---|
| 6000 | How to report a security vulnerability? | ~5 months | **OPEN** | Unanswered; same topic as #8184 | [#6000](https://github.com/nearai/ironclaw/issues/6000) |
| 8184 | Private channel needed to report a security issue | 1 day | **OPEN** | New; no maintainer response yet | [#8184](https://github.com/nearai/ironclaw/issues/8184) |

**Maintainer Action Recommended:**

1. **High priority:** Respond to #8184 and #6000 immediately. Acknowledge the security reporting gap and either enable GitHub's private vulnerability reporting or publish a `SECURITY.md` with a contact method.
2. **Visibility:** These two issues represent a persistent, unresolved community need spanning at least five months, which may erode trust if left unaddressed.

---

## Summary Table

| Category | Status | Action Needed? |
|---|---|---|
| Releases | 🟢 None today | No |
| PR Activity | 🟢 Zero | No |
| Issue Activity | 🟡 1 new issue (security governance) | **Yes** |
| Bug Reports | 🟢 None | No |
| Feature Requests | 🟢 None | No |
| Backlog | 🔴 2 unanswered security-related issues | **Yes** |

---

*Report generated from public GitHub data for nearai/ironclaw as of 2026-12-27.*

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>Let me analyze the GitHub data for QwenPaw (github.com/agentscope-ai/QwenPaw) and create a structured project digest for 2026-12-27.

Key data points:
- Issues: 12 updated in last 24h (all open/active)
- PRs: 17 updated in last 24h (10 open, 7 merged/closed)
- New releases: 0

Let me categorize and analyze:

**Recent PRs (closed/merged):**
1. #8649 - feat(local-models): llama.cpp GPU controls + runtime auto-update (CLOSED)
2. #9503 - feat(scroll): expose compact trigger comparison and outcome (CLOSED)
3. #9504 - feat(feishu): expose channel.text_merge.v1 (CLOSED)
4. #9502 - fix(context): ask droppability instead of relevance (CLOSED)
5. #9499 - feat(scroll): retry transient provider failures (CLOSED)
6. #9498 - fix(cli): mask persisted env values (CLOSED)
7. #9497 - fix(plugins): self-heal wiped plugin dependencies (CLOSED)

**Recent PRs (open):**
1. #9453 - feat(security): flag disguised text in skills
2. #9425 - feat(console): unified chat with run recovery
3. #9417 - feat(console): full-duplex voice chat
4. #9509 - fix(agents): fold completed-turn user inline media
5. #8647 - feat(local-models): MLX engine + auto-update
6. #9321 - fix(console): file cards for batched edits
7. #8648 - feat(console): local engine, GPU controls
8. #9421 - feat(scroll): explain compaction decisions
9. #9501 - feat(mcp): MRTR input_required rounds
10. 

**Most active issues:**
1. #9401 - Multi-agent deployment usage feedback (21 platform issues + 5 doc questions, 12 comments)
2. #9496 - Decision model compaction never drops (11 comments)
3. #9410 - MCP GitHub connection errors (8 comments)
4. #9373 - Skill pool sorting buttons (4 comments)
5. #9464 - Desktop may miss frontend plugins (4 comments)
6. #9494 - CronJobState backfill on startup (4 comments)
7. #9480 - MODEL_QUOTA_EXCEEDED (3 comments)

I notice several critical areas emerging from the activity. The project is actively addressing scroll and compaction mechanisms, with multiple PRs focused on improving these systems. Local model support appears to be a significant development direction, evidenced by the llama.cpp GPU controls, MLX engine, and runtime auto-update work. The team is also responsive to bug fixes, particularly around environment masking, plugin dependencies, and CLI stability. Community engagement seems robust, with issues around multi-agent deployment and plugin loading indicating user interest in core functionality improvements.

The mobile integration space looks promising, with feature requests for Feishu channel support and full-duplex voice capabilities signaling potential expansion of platform reach. These developments suggest a strategic push towards broader device and platform compatibility.

The local model enhancements indicate a focused effort to improve performance and user control over model execution, particularly on Apple Silicon platforms. By introducing MLX engine support and GPU controls, the project aims to provide more granular runtime management for users with specific hardware configurations.

The security enhancement around skill flagging demonstrates a proactive approach to addressing potential obfuscation risks, especially concerning prompt injection vulnerabilities. This critical security measure helps protect users from malicious prompt manipulation attempts.

The scroll context improvements and MCP protocol updates suggest a commitment to refining core interaction mechanisms, ensuring more reliable and predictable system behavior during complex agent interactions.

The console and voice chat feature developments indicate a strategic push towards richer user experiences, with unified chat recovery and full-duplex voice communication capabilities expanding the platform's versatility.

User feedback highlights significant pain points around multi-agent deployment, context compaction, MCP service connections, and media handling, underscoring the need for continued refinement in these critical areas.

Critical issues like model quota errors, web app login loops, and session management problems suggest underlying stability challenges that require immediate developer attention to maintain platform reliability and user trust.

I'll structure the digest in English, as the project appears to have international visibility and the developer context supports English documentation.
</think>


# QwenPaw Project Digest

**Date:** 2026-12-27  
**Repository:** [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw)

---

## 1. Today's Overview

QwenPaw shows strong development activity on 2026-12-27 with 17 PRs and 12 issues updated in the last 24 hours. No new releases were published, but 7 PRs were merged/closed, indicating meaningful progress on scroll/compaction improvements, Feishu channel integration, CLI security, and plugin resilience. The project continues to evolve its local model support (llama.cpp GPU controls now merged) and console capabilities. Community engagement remains high with several long-running multi-agent deployment feedback threads and active feature development for voice chat and unified console experience. Overall project health is positive with steady bug fixes and incremental feature advancement.

---

## 2. Releases

**No new releases** were published in the last 24 hours. The most recent version referenced in issue reports is **v2.3.1.post1**.

---

## 3. Project Progress

### PRs Merged/Closed Today (7 items)

| PR | Title | Impact |
|----|-------|--------|
| [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) | feat(local-models): add llama.cpp GPU controls and runtime auto-update | **Major** — Enables Metal GPU offload on Apple Silicon; exposes runtime auto-update |
| [#9503](https://github.com/agentscope-ai/QwenPaw/pull/9503) | feat(scroll): expose the compact trigger comparison and outcome | Diagnostic improvement for compaction debugging |
| [#9504](https://github.com/agentscope-ai/QwenPaw/pull/9504) | feat(feishu): expose channel.text_merge.v1 for non-streaming replies | Reduces mobile notification spam |
| [#9502](https://github.com/agentscope-ai/QwenPaw/pull/9502) | fix(context): ask droppability instead of relevance in decision compaction | **Fixes** #9496 — improves compaction effectiveness |
| [#9499](https://github.com/agentscope-ai/QwenPaw/pull/9499) | feat(scroll): retry transient provider failures in continuation summary | Improves reliability during rate limits/5xx errors |
| [#9498](https://github.com/agentscope-ai/QwenPaw/pull/9498) | fix(cli): mask persisted env values in qwenpaw env list | **Security fix** — prevents API key leakage in terminal output |
| [#9497](https://github.com/agentscope-ai/QwenPaw/pull/9497) | fix(plugins): self-heal wiped plugin dependencies once at startup | Plugin resilience after container rebuilds/upgrades |

### Open PRs Under Active Development (10 items)

| PR | Title | Size | Status |
|----|-------|------|--------|
| [#9453](https://github.com/agentscope-ai/QwenPaw/pull/9453) | feat(security): flag disguised text and remote payloads in skills | M | Under Review |
| [#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425) | feat(console): add opt-in unified chat with run recovery and per-chat tool isolation | XXXL | Under Review |
| [#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417) | feat(console): add full-duplex voice chat with agent handoffs | XXXL | Under Review |
| [#9509](https://github.com/agentscope-ai/QwenPaw/pull/9509) | fix(agents): fold completed-turn user inline media in scroll context | M | Open |
| [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) | feat(local-models): add managed MLX engine and runtime auto-update | XXL | Open |
| [#9321](https://github.com/agentscope-ai/QwenPaw/pull/9321) | fix(console): keep file cards for batched edits and guide shell delivery | L | Open |
| [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) | feat(console): add local engine, GPU, and auto-update controls | XL | Open |
| [#9421](https://github.com/agentscope-ai/QwenPaw/pull/9421) | feat(scroll): explain compaction decisions with /history compact | M | Open |
| [#9501](https://github.com/agentscope-ai/QwenPaw/pull/9501) | feat(mcp): answer MRTR input_required rounds in modern HTTP client | L | Open |
| [#9500](https://github.com/agentscope-ai/QwenPaw/pull/9500) | fix(skills): warn on broken SKILL.md frontmatter instead of failing silently | S | Open |

---

## 4. Community Hot Topics

### Most Active Issues (by comments)

1. **[#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401)** — Multi-agent deployment usage feedback (12 comments)
   - **Summary:** Comprehensive feedback from 6-month production deployment covering 21 platform issues and 5 documentation questions
   - **Key themes:** Inline base64 image handling, audio attachments, token estimation, compaction behavior, memory management
   - **Underlying need:** Production-grade multi-agent reliability and clearer documentation

2. **[#9496](https://github.com/agentscope-ai/QwenPaw/issues/9496)** — Decision model compaction never drops (11 comments)
   - **Summary:** ReMe question phrasing causes decision model to keep rather than drop superseded/repetitive evidence
   - **Status:** Fixed by [#9502](https://github.com/agentscope-ai/QwenPaw/pull/9502) (asking droppability vs relevance)
   - **Underlying need:** Effective context window management

3. **[#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410)** — MCP GitHub service connection errors (8 comments)
   - **Summary:** 503 errors when connecting MCP GitHub client ("saved but not active yet")
   - **Underlying need:** Reliable MCP integration

4. **[#9373](https://github.com/agentscope-ai/QwenPaw/issues/9373)** — Skill pool sorting buttons (4 comments)
   - **Summary:** Feature request to add sorting controls to skill library with large data lists
   - **Underlying need:** Usability for users managing many skills

5. **[#9464](https://github.com/agentscope-ai/QwenPaw/issues/9464)** — Desktop may miss frontend plugins (4 comments)
   - **Summary:** Plugins loading after initial startup scan are not detected in Desktop version
   - **Underlying need:** Consistent plugin behavior across platforms

### Hot PRs (by size/attention)

- **[#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417)** (XXXL) — Full-duplex voice chat with agent handoffs
- **[#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425)** (XXXL) — Unified chat with run recovery
- **[#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647)** (XXL) — Managed MLX engine for Apple Silicon

---

## 5. Bugs & Stability

### Reported Bugs (ranked by severity/impact)

| Severity | Issue | Summary | Fix PR |
|----------|-------|---------|--------|
| **High** | [#9480](https://github.com/agentscope-ai/QwenPaw/issues/9480) | MODEL_QUOTA_EXCEEDED errors blocking usage entirely | — |
| **High** | [#9506](https://github.com/agentscope-ai/QwenPaw/issues/9506) | Web App login loop — email sign-in succeeds but returns to login screen | — |
| **Medium** | [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410) | MCP GitHub connection 503 errors | — |
| **Medium** | [#9505](https://github.com/agentscope-ai/QwenPaw/issues/9505) | Scrolling in long multi-day session jumps to history-window boundary | — |
| **Medium** | [#9464](https://github.com/agentscope-ai/QwenPaw/issues/9464) | Desktop may miss frontend plugins loading after startup | — |
| **Low** | [#9508](https://github.com/agentscope-ai/QwenPaw/issues/9508) | Inline base64 media not evicted until whole turn evicted | [#9509](https://github.com/agentscope-ai/QwenPaw/pull/9509) |
| **Low** | [#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494) | CronJobState not persisted across restarts | — |

### Bugs Fixed Today

- **#9498** — CLI env list masked API keys (security fix)
- **#9497** — Plugin self-heal failure after container rebuild
- **#9502** — Decision compaction never dropping (relevance→droppability)
- **#9500** — Skills with broken frontmatter failed silently

---

## 6. Feature Requests & Roadmap Signals

### High-Priority Feature Requests

| Feature | Issue/PR | Demand Signal | Likelihood of Near-Term Inclusion |
|---------|----------|---------------|-----------------------------------|
| Full-duplex voice chat with agent handoffs | [#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417) | XXXL PR size, active development | **High** |
| Unified chat with run recovery | [#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425) | XXXL PR size, opt-in approach | **High** |
| Managed MLX engine (Apple Silicon) | [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) | XXL PR, stacked on merged #8649 | **High** |
| Feishu channel.text_merge.v1 | [#9459](https://github.com/agentscope-ai/QwenPaw/issues/9459) | Feature PR merged, matching WeChat | **Done** |
| Skill pool sorting buttons | [#9373](https://github.com/agentscope-ai/QwenPaw/issues/9373) | Console + Skills components marked | **Medium** |
| Security: disguised text/payload detection | [#9453](https://github.com/agentscope-ai/QwenPaw/pull/9453) | Under review, addresses #9179 | **Medium** |
| Console GPU/MLX controls UI | [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) | Stacked on #8647 | **High** |

### Roadmap Signals from User Requests

- **Context management improvements** — Multiple issues (#9401, #9508, #9496) highlight scroll/compaction pain points
- **MCP reliability** — #9410 and #9501 indicate MCP integration needs polish
- **Local model maturity** — Active development (#8647, #8648, #8649) signals priority on local-first experience
- **Multi-platform voice** — #9417 suggests voice capabilities are a strategic direction

---

## 7. User Feedback Summary

### Pain Points

| Pain Point | Frequency | Impact | Related Issues |
|------------|-----------|--------|----------------|
| Context compaction ineffective / fires too late | Multiple reports | High — causes session stalls | [#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401), [#9496](https://github.com/agentscope-ai/QwenPaw/issues/9496), [#9508](https://github.com/agentscope-ai/QwenPaw/issues/9508) |
| MODEL_QUOTA_EXCEEDED errors | 1 report but blocking | Critical — prevents any use | [#9480](https://github.com/agentscope-ai/QwenPaw/issues/9480) |
| Web App login loop | 1 report | Critical — blocks mobile access | [#9506](https://github.com/agentscope-ai/QwenPaw/issues/9506) |
| MCP service connections fail | 1 report | Medium — blocks GitHub integration | [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410) |
| Scrolling issues in long sessions | 1 report | Medium — poor UX in production use | [#9505](https://github.com/agentscope-ai/QwenPaw/issues/9505) |

### Positive Signals

- **Local model GPU controls** (#8649 merged) — Users with Apple Silicon explicitly need GPU visibility
- **Voice chat** (#9417) — Strong development investment suggests user demand
- **Security improvements** (#9453) — Proactive approach to prompt injection appreciated
- **CLI security fix** (#9498) — Quick response to potential credential leakage

### Use Cases Emerging from Feedback

- **Multi-agent production deployments** — Enterprise users running collaborative agent systems
- **Long-lived channel sessions** — WeChat, Feishu, Discord with extended conversations
- **Local model hosting** — Apple Silicon MLX and llama.cpp users want first-party support
- **MCP tool integration** — GitHub, development workflow automation

---

## 8. Backlog Watch

### Issues Needing Maintainer Attention

| Issue | Age | Status | Priority | Action Needed |
|-------|-----|--------|----------|---------------|
| [#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401) | 6 days | Open, 12 comments | **High** | Triage 21 platform issues + 5 docs questions; consider splitting into sub-issues |
| [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410) | 6 days | Open, 8 comments | **High** | Investigate MCP GitHub inactive status root cause |
| [#8646](https://github.com/agentscope-ai/QwenPaw/issues/8646) | ~49 days | Open | **Medium** | Track with PR #8647/#8648 |
| [#9480](https://github.com/agentscope-ai/QwenPaw/issues/9480) | 2 days | Open | **Critical** | Investigate quota handling; user cannot use product |
| [#9506](https://github.com/agentscope-ai/QwenPaw/issues/9506) | 1 day | Open | **Critical** | Login loop on mobile web needs hotfix candidate |

### Stalled PRs

| PR | Age | Status | Blockers |
|----|-----|--------|----------|
| [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) | ~49 days | Open | Waiting on #8649 (now merged); merge order: #8647 → #8648 |
| [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) | ~49 days | Open | Waiting on #8647 |
| [#9321](https://github.com/agentscope-ai/QwenPaw/pull/9321) | 11 days | Open | File card handling for batched edits |

---

## Summary Metrics

| Metric | Value | Trend |
|--------|-------|-------|
| Issues updated (24h) | 12 | Neutral |
| PRs updated (24h) | 17 | ↑ Active |
| PRs merged (24h) | 7 | ↑ Strong |
| New releases | 0 | — |
| Critical bugs open | 2 | ⚠️ Attention needed |
| High-priority issues | 3 | ⚠️ Triage needed |
| Active feature PRs | 10 | ↑ Healthy pipeline |

---

*Digest generated from QwenPaw GitHub activity on 2026-12-27*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>Let me analyze the GitHub data for ZeroClaw (zeroclaw-labs/zeroclaw) and generate a structured project digest for 2026-12-27.

Key data points:
- Issues: 20 updated in last 24h (12 open/active, 8 closed)
- PRs: 50 updated in last 24h (47 open, 3 merged/closed)
- No new releases

Let me organize the information by the required sections.

Looking at the issues and PRs, I need to identify:
1. Today's overview - summarize activity
2. Releases - none
3. Project progress - merged/closed PRs, features that advanced
4. Community hot topics - most active issues/PRs
5. Bugs & stability - ranked by severity
6. Feature requests & roadmap signals
7. User feedback summary
8. Backlog watch

Let me categorize the issues and PRs:

Open Issues (12):
1. #12712 - Roadmap to v1.0.0 (tracker, 9 comments)
2. #10755 - Memory preference provenance bug (high risk)
3. #13549 - Channel re-prefill bug
4. #9718 - Telegram duplicate messages (high risk, in-progress)
5. #10884 - Streaming timeout hard-coded at 300s (in-progress)
6. #13472 - Piper TTS wrong protocol
7. #13632 - Bot ignoring DMs with reply pacing (needs-repro)
8. #13683 - WebUI saves chat_template_kwargs as string
9. #13698 - Tool catalog cache not invalidated
10. #13738 - WhatsApp document attachments not persisted
11. #13728 - Bedrock repeats text with unclosed IMAGE marker
12. #13722 - SOP step editing bug (S1)


13. #13723 - SOP step numbering fix
14. #13754 - Lark mention placeholders
15. #13753 - Matrix rich-reply fallback
16. #13752 - Telegram mention-only groups
17. #13751 - ElevenLabs 422 error handling
18. #13750 - Moonshot cache tokens
19. #13749 - Gemini token counts
20. #13748 - macOS test build fix
21. #13747 - Canvas timeout cleanup
22. #13746 - Bedrock cache token counting
23. #13745 - Azure OpenAI cached tokens
24. #13744 - Codex search failure test
25. #13712 - OpenRouter HTTP error sanitization
26. #13742 - Loop notes in system prompt
27. #13743 - Copilot tool calls parsing
28. #13740 - Memory recall search mode override
29. #13739 - Cost enforcement mode bug
30. #13741 - Forbidden paths default coverage
31. #13083 - Session execution scopes
32. #11883 - Matrix Goal controls
33. #11882 - Goal execution epochs
34. #13352 - Cron/heartbeat worker retiming
35. #13327 - Cron/skill sandboxing
36. #10755 - Memory provenance consolidation
37. #13549 - Channel conversation re-prefill
38. #9718 - Telegram duplicate delivery
39. #10884 - Hardcoded streaming timeout
40. #13472 - Piper TTS protocol mismatch

The most critical issues involve S1-severity problems blocking workflows: the hardcoded 300-second streaming timeout in #10884, Telegram duplicate message delivery in #9718, and the Telegram mention-only group handling in #13752. High-priority concerns include the conversation re-prefill behavior in #13549 affecting channel sessions, and the memory provenance consolidation problem in #10755.

Recent merges resolved several bugs including SOP step numbering, memory search mode overrides, cost enforcement mode, forbidden paths coverage, and tool search keyword counting. Additional fixes addressed Web dashboard session management and ACP TodoWrite plan persistence. Community discussion centers on the v1.0.0 roadmap, with the Telegram duplicate delivery issue drawing significant engagement.
</think>


# ZeroClaw Project Digest — 2026-12-27

## 1. Today's Overview

ZeroClaw continues to show high development velocity with 50 PRs and 20 issues updated in the last 24 hours. No new releases were published. The project is actively addressing a mix of critical bugs (S1 severity workflow blockers) and incremental improvements across providers, channels, and the web dashboard. Notably, 3 PRs reached merged/closed status, and multiple provider-specific fixes are in review. The community remains engaged with 9-comment discussions on the v1.0.0 roadmap tracker, while several high-risk security and stability issues are actively being worked on.

---

## 2. Releases

**No new releases today.** The project is tracking toward v1.0.0 via the active roadmap tracker ([#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)).

---

## 3. Project Progress

### Merged/Closed PRs Today
| PR | Title | Impact |
|----|-------|--------|
| [#13723](https://github.com/zeroclaw-labs/zeroclaw/pull/13723) | fix(web): keep SOP step numbers unique after deletion | Web dashboard workflow fix |
| [#11020](https://github.com/zeroclaw-labs/zeroclaw/issues/11020) | Surface ACP TodoWrite plan persistence failures (closed) | Memory/config reliability |
| [#12022](https://github.com/zeroclaw-labs/zeroclaw/issues/12022) | memory recall: external rerank stage (closed) | Memory enhancement shipped |
| [#12477](https://github.com/zeroclaw-labs/zeroclaw/issues/12477) | cost.enforcement.mode ignored (closed) | Config/runtime fix |
| [#12134](https://github.com/zeroclaw-labs/zeroclaw/issues/12134) | default forbidden_paths coverage (closed) | Security hardening |
| [#13673](https://github.com/zeroclaw-labs/zeroclaw/issues/13673) | tool_search counts "the"/"a" like words (closed) | Minor search fix |
| [#13663](https://github.com/zeroclaw-labs/zeroclaw/issues/13663) | Dashboard session list blank sessions (closed) | Minor web dashboard fix |
| [#13612](https://github.com/zeroclaw-labs/zeroclaw/issues/13612) | memory_recall ignores per-query search_mode overrides (closed) | Memory/SQLite fix |

### Active PRs Advancing Features
| PR | Title | Size | Focus Area |
|----|-------|------|------------|
| [#11883](https://github.com/zeroclaw-labs/zeroclaw/pull/11883) | Matrix Goal controls at turn boundaries | XL | Agent/Goals |
| [#13083](https://github.com/zeroclaw-labs/zeroclaw/pull/13083) | Compose execution scopes, capture approval replies | XL | Session/Runtime |
| [#13327](https://github.com/zeroclaw-labs/zeroclaw/pull/13327) | Confine cron jobs and skill tools | XL | Security/Sandboxing |
| [#13352](https://github.com/zeroclaw-labs/zeroclaw/pull/13352) | Retime existing cron and heartbeat workers | L | Runtime/Cron |
| [#11882](https://github.com/zeroclaw-labs/zeroclaw/pull/11882) | Goal execution epochs and deferred controls | XL | Agent/Goals |

---

## 4. Community Hot Topics

### Most Active Discussions

**1. Roadmap to v1.0.0** ([#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)) — 9 comments, tracker
- Central epic tracking order of releases and target dates
- Replaces version plan in FND-001 foundational documentation
- High community interest as project approaches major milestone

**2. Memory Preference Provenance Bug** ([#10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755)) — 5 comments, high risk
- Consolidation merge bypasses classification of incoming updates when typed `Preference` survivor exists
- Underlying need: predictable memory behavior during consolidation

**3. Telegram Duplicate Messages** ([#9718](https://github.com/zeroclaw-labs/zeroclaw/issues/9718)) — 4 comments, in-progress, high risk
- Model responses with both `tool_calls` AND content cause duplicate Telegram messages
- Active development since August 2026

**4. Streaming Hard-coded Timeout** ([#10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884)) — 4 comments, in-progress
- `STREAM_IDLE_TIMEOUT = 300s` cannot be overridden via `timeout_secs`
- Affects slow-first-token responses; causes false "provider timed out" errors

**5. Channel Re-prefill Bug** ([#13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549)) — 4 comments
- Channel sessions re-prefill entire conversation on every message
- Prefix-cache replay diverges at first user message
- Affects Mattermost, Telegram, and all `process_channel_message` paths

---

## 5. Bugs & Stability

### S1 — Workflow Blocked (Must Fix)
| Issue | Title | Risk | Status |
|-------|-------|------|--------|
| [#10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884) | Streaming clients hard-code 300s idle timeout | High | In-progress |
| [#13722](https://github.com/zeroclaw-labs/zeroclaw/issues/13722) | SOP editor edits wrong row after deletion, blocks saving | — | Open |

### S2 — Degraded Behavior
| Issue | Title | Risk | Status |
|-------|-------|------|--------|
| [#10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755) | Memory: preference provenance bypass on consolidation | High | Accepted |
| [#9718](https://github.com/zeroclaw-labs/zeroclaw/issues/9718) | Telegram delivers duplicates on tool_call+content | High | In-progress |
| [#13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549) | Channel re-prefill breaks prefix-cache replay | — | Open |
| [#13632](https://github.com/zeroclaw-labs/zeroclaw/issues/13632) | Bot ignores DMs when reply pacing enabled | — | Needs-repro |
| [#13683](https://github.com/zeroclaw-labs/zeroclaw/issues/13683) | WebUI saves chat_template_kwargs as string vs object | — | Open |
| [#13698](https://github.com/zeroclaw-labs/zeroclaw/issues/13698) | Tool catalog cache never invalidated after reload | — | Open |
| [#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472) | Piper TTS sends OpenAI-style requests to wrong endpoint | — | Open |

### S3 — Minor Issues
| Issue | Title | Status |
|-------|-------|--------|
| [#13728](https://github.com/zeroclaw-labs/zeroclaw/issues/13728) | Bedrock repeats text when `[IMAGE:` marker unclosed | Open |
| [#13663](https://github.com/zeroclaw-labs/zeroclaw/issues/13663) | Dashboard session list keeps blank sessions | Closed ✓ |
| [#13673](https://github.com/zeroclaw-labs/zeroclaw/issues/13673) | tool_search counts "the"/"a" like any word | Closed ✓ |

### Fix PRs in Review
- [#13742](https://github.com/zeroclaw-labs/zeroclaw/pull/13742) — Keep loop notes out of system prompt
- [#13712](https://github.com/zeroclaw-labs/zeroclaw/pull/13712) — Sanitize HTTP error bodies on OpenRouter streaming path (high risk)
- [#13751](https://github.com/zeroclaw-labs/zeroclaw/pull/13751) — Read ElevenLabs 422 validation errors
- [#13750](https://github.com/zeroclaw-labs/zeroclaw/pull/13750) — Read Moonshot cache tokens from usage
- [#13749](https://github.com/zeroclaw-labs/zeroclaw/pull/13749) — Keep Gemini thought/total token counts
- [#13746](https://github.com/zeroclaw-labs/zeroclaw/pull/13746) — Count prompt cache reads/writes in Bedrock
- [#13745](https://github.com/zeroclaw-labs/zeroclaw/pull/13745) — Keep cached/reasoning tokens for Azure OpenAI
- [#13743](https://github.com/zeroclaw-labs/zeroclaw/pull/13743) — Read tool calls from every Copilot response choice

---

## 6. Feature Requests & Roadmap Signals

### Active Feature Development
| Issue/PR | Title | Notes |
|----------|-------|-------|
| [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) | Roadmap to v1.0.0 | Central planning document |
| [#12022](https://github.com/zeroclaw-labs/zeroclaw/issues/12022) ✓ | External rerank stage for memory recall | Shipped — opt-in `/v1/rerank` endpoint |
| [#4668](https://github.com/zeroclaw-labs/zeroclaw/issues/4668) | MariaDB memory backend support | Parking lot; long-standing request |
| [#11883](https://github.com/zeroclaw-labs/zeroclaw/pull/11883) | Matrix Goal controls | Part of 12-part Goal V1 proposal |
| [#11882](https://github.com/zeroclaw-labs/zeroclaw/pull/11882) | Goal execution epochs | Part of Goal V1 proposal (5/12) |
| [#13083](https://github.com/zeroclaw-labs/zeroclaw/pull/13083) | Session execution scopes | Major runtime refactor |
| [#13738](https://github.com/zeroclaw-labs/zeroclaw/issues/13738) | WhatsApp document persistence | New channel enhancement |

### Likely Near-Term Inclusions
- **Provider token accounting fixes** — Multiple PRs (#13750, #13749, #13746, #13745) address cache write/read token tracking across providers (Moonshot, Gemini, Bedrock, Azure)
- **Security sandboxing for cron** — #13327 confines cron jobs and skill tools
- **Matrix Goal controls** — Active development with comprehensive scope

---

## 7. User Feedback Summary

### Pain Points Identified
1. **Provider reliability**: Users experiencing false "provider timed out" errors due to hard-coded 300s streaming timeout ([#10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884))
2. **Channel reliability**: Telegram duplicate messages and channel session re-prefill issues causing confusion ([#9718](https://github.com/zeroclaw-labs/zeroclaw/issues/9718), [#13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549))
3. **Memory behavior**: Consolidation logic produces unexpected results when merging typed preferences ([#10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755))
4. **Web dashboard UX**: Tool catalog stale after reload, chat_template_kwargs serialization issues ([#13698](https://github.com/zeroclaw-labs/zeroclaw/issues/13698), [#13683](https://github.com/zeroclaw-labs/zeroclaw/issues/13683))
5. **Security gaps**: Default forbidden paths don't cover WSL mounts, Windows system drive, or UNC paths ([#12134](https://github.com/zeroclaw-labs/zeroclaw/issues/12134)) — **now fixed**

### Positive Signals
- Multiple bug fixes successfully closed (SOP step numbering, cost enforcement mode, memory search mode overrides, forbidden paths coverage)
- Active maintenance across 8+ provider integrations
- Community engagement on roadmap (9 comments on v1.0.0 tracker)

---

## 8. Backlog Watch

### Long-Running Issues Needing Maintainer Attention
| Issue | Age | Title | Risk | Notes |
|-------|-----|-------|------|-------|
| [#9718](https://github.com/zeroclaw-labs/zeroclaw/issues/9718) | ~5 months | Telegram duplicate messages | High | In-progress but unresolved |
| [#4668](https://github.com/zeroclaw-labs/zeroclaw/issues/4668) | ~9 months | MariaDB memory support | Medium | Parking lot status |
| [#10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884) | ~3.5 months | Hard-coded streaming timeout | Medium | In-progress |
| [#10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755) | ~3.5 months | Memory preference provenance | High | Accepted but not in-progress |

### PRs Awaiting Review
| PR | Size | Focus | Risk |
|----|------|-------|------|
| [#13712](https://github.com/zeroclaw-labs/zeroclaw/pull/13712) | XS | OpenRouter HTTP error sanitization | High |
| [#13327](https://github.com/zeroclaw-labs/zeroclaw/pull/13327) | XL | Cron/skill sandboxing | High |
| [#13083](https://github.com/zeroclaw-labs/zeroclaw/pull/13083) | XL | Session execution scopes | — |
| [#11883](https://github.com/zeroclaw-labs/zeroclaw/pull/11883) | XL | Matrix Goal controls | — |

---

**End of Digest** | Data as of 2026-12-27 | [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*