# OpenClaw Ecosystem Digest 2026-12-17

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-17 02:44 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

<think>Let me analyze the provided GitHub data for OpenClaw and create a structured project digest for 2026-12-17.

First, let me identify key data points:

**Releases:**
- v2026.12.15-beta.2 - delivery check retry fix, scheduled jobs in named sessions now send results back
- v2026.12.13 - 162 commits, 121 PRs, 49 contributors

**Issues:**
- 500 total issues (256 open, 244 closed in last 24h)
- Top issues by comment count:
  1. #164294 - Gateway state DB WAL auto-checkpoint never completes (47 comments, P2)
  2. #191944 - Gateway stop fails on macOS (41 comments, P2)
  3. #150635 - Short-term recall retention bug (36 comments, P2)
  4. #192547 - Reduce Gateway startup memory on ARM64 (33 comments, P2)
  5. #181662 - npm update keeps Gateway stopped ~19 min (23 comments, P2)

**P0/P1 issues:**
- #169844 - Control UI Gateway update on Windows hangs (P0, ux-release-blocker)
- #181120 - macOS Gateway stops responding (P1, crash-loop)
- #179698 - Isolated cron rollovers pinned by usageFamilySessionIds (P1, session-state)
- #219387 - Background usage-refresh failure replaces worker host (P1, message-loss)
- #211588 - Plugin loads during agent runs recopy packages (P1, crash-loop)
- #213334 - Update ownership detection fails on Windows (P0, regression, ux-release-blocker)
- #180508 - Inbound images: normalize AVIF like HEIC (P0, ux-release-blocker)

**PRs:**
- 500 total PRs (272 open, 228 merged/closed in last 24h)


- #225417 - fix(harness): preserve yieldExecWakeArmed and yieldMessageWaitRegistered
- #225028 - fix: keep Incognito drafts recoverable during updates
- #225491 - fix: stop frequent updates from accumulating builds
- #225501 - feat(qa): add Chaos Claw coverage for settled worker handoffs
- #225267 - fix(cli): let owners run and edit automations without admin
- #225499 - perf(workers): avoid repeatedly serializing pending skill uploads
- #225488 - fix(amazon-bedrock-mantle): keep Claude 5.5 prices on 5.5 rows

The repository shows significant activity with a mix of bug fixes, performance improvements, and feature additions. Notable work includes addressing Windows gateway update issues, improving CLI automation permissions, and refining cloud pricing accuracy.

Memory constraints on ARM64 platforms, macOS gateway responsiveness, and Windows startup delays are critical stability concerns. Cron rollover handling and background worker refresh failures also require attention. The project is actively addressing UI/UX friction through incremental fixes to Incognito drafts and update accumulation, while maintaining feature development in testing, CLI, and performance optimization areas.
</think>


# OpenClaw Project Digest — 2026-12-17

---

## 1. Today's Overview

OpenClaw maintains high activity with 500 Issues and 500 Pull Requests updated in the last 24 hours, split roughly evenly between open/active and closed/merged states. The project shipped two releases—**v2026.12.15-beta.2** and **v2026.12.13**—introducing improvements to delivery retry behavior and scheduled job result reporting. The community is actively engaged across critical areas: stability (memory constraints, crash loops), platform-specific issues (macOS, Windows, ARM64), and UX refinements (Incognito drafts, command denial notes). Four P0/P1 issues remain open that could impact release readiness, with several fix PRs already under review.

---

## 2. Releases

### v2026.12.15-beta.2
**Delivery & Scheduling Improvements**

- **Delivery retry coordination**: OpenClaw now waits for the result of an in-progress retry instead of sending a duplicate reply when a delivery check is still retrying. Thanks @etzelm. ([Issue #201525](https://github.com/openclaw/openclaw/issues/201525))
- **Scheduled jobs in named sessions**: Results and failure alerts from scheduled jobs running in a named session are now sent back to the originating chat where the job was created.

### v2026.12.13
**Full Release — 162 commits · 121 pull requests · 49 contributors**

- Release notes and changelog available in dual formats via the [official documentation](https://docs.openclaw.ai/releases/20...).
- Indicates significant cross-functional contribution from the community in this cycle.

---

## 3. Project Progress

### Merged/Closed Activity (Last 24h)

| PR | Description | Impact |
|----|-------------|--------|
| [#225502](https://github.com/openclaw/openclaw/pull/225502) | **improve(ci):** Speed up timing metadata collection | CI efficiency |
| [#225497](https://github.com/openclaw/openclaw/pull/225497) | **refactor(agents):** Simplify CLI run preparation tests | Test maintainability |
| [#225467](https://github.com/openclaw/openclaw/pull/225467) | **refactor(codex):** Reuse thread lifecycle test setup | Test maintainability |
| [#223426](https://github.com/openclaw/openclaw/pull/223426) | **fix(release):** Skip unused validator assets on build-only releases | Build performance |

### Active Open PRs Advancing Features/Fixes

| PR | Description | Status | Risk |
|----|-------------|--------|------|
| [#225417](https://github.com/openclaw/openclaw/pull/225417) | **fix(harness):** Preserve `yieldExecWakeArmed` and `yieldMessageWaitRegistered` in Codex/Copilot | Open, Size S | — |
| [#225501](https://github.com/openclaw/openclaw/pull/225501) | **feat(qa):** Add Chaos Claw coverage for settled worker handoffs | Open, Size XL | — |
| [#225267](https://github.com/openclaw/openclaw/pull/225267) | **fix(cli):** Let owners run/edit automations without admin | Waiting on author | Compatibility |
| [#225499](https://github.com/openclaw/openclaw/pull/225499) | **perf(workers):** Avoid repeatedly serializing pending skill uploads | Open, Size S | — |
| [#225488](https://github.com/openclaw/openclaw/pull/225488) | **fix(amazon-bedrock-mantle):** Keep Claude 5.5 prices on 5.5 rows | Ready for review | — |
| [#225377](https://github.com/openclaw/openclaw/pull/225377) | **fix:** Let scheduled automations publish and get result in same turn | Ready for review | — |
| [#225429](https://github.com/openclaw/openclaw/pull/225429) | **feat:** Run command on saved SSH machine, show name in chat | Ready for review | Security-sensitive |
| [#225505](https://github.com/openclaw/openclaw/pull/225505) | **fix:** Apply instruction changes in running chat without losing prompt cache | Open, Size XL | Session state |
| [#225450](https://github.com/openclaw/openclaw/pull/225450) | **feat:** Add note when approving/denying a command | Ready for review | Security-sensitive |

---

## 4. Community Hot Topics

### Most Active Issues (by Comment Count)

| Issue | Title | Comments | Priority | Key Theme |
|-------|-------|----------|----------|-----------|
| [#164294](https://github.com/openclaw/openclaw/issues/164294) | Gateway state DB WAL auto-checkpoint never completes | 47 | P2 | **Data integrity / stability** |
| [#191944](https://github.com/openclaw/openclaw/issues/191944) | Gateway stop/stop --force fail on macOS | 41 | P2 | **Platform: macOS** |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) | Short-term recall retention evicts entries nightly | 36 | P2 | **Memory / dreaming deep phase** |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) | Reduce Gateway startup memory on ARM64 | 33 | P2 | **Resource constraints** |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update keeps Gateway stopped ~19 min | 23 | P2 | **Update UX / downtime** |

### Underlying Needs Analysis

**1. WAL Checkpoint Blocking (#164294)** — Long-standing data integrity concern where the SQLite WAL auto-checkpoint on `state/openclaw.sqlite` is perpetually blocked. This suggests session state persistence under load may be fragile. Community needs confidence that the database layer is reliable for production deployments.

**2. macOS Platform Stability (#191944, #181120)** — Two separate macOS-specific issues (process ancestry inspection failure, main thread blocked on MessagePort close) indicate platform-specific threading/process management gaps. Apple Silicon and Intel Macs both affected.

**3. Memory Efficiency (#192547, #211588)** — Strong signal that OpenClaw's memory footprint on constrained environments (ARM64, 1 GiB limits) is problematic. Plugin loading during agent runs adds 2.5–11.7s stalls, compounding the problem.

**4. Cron & Scheduled Jobs (#181662, #179698, #217654)** — Multiple issues around cron job lifecycle: long activation delays, session pinning preventing disk reclamation, and delivery timing for recurring announces. This is a mature but still evolving subsystem.

---

## 5. Bugs & Stability

### P0 Issues (Release Blockers)

| Issue | Title | Severity | Platform | Status |
|-------|-------|----------|----------|--------|
| [#169844](https://github.com/openclaw/openclaw/issues/169844) | Control UI Gateway update hangs on Windows at "Activating" | **P0** | Windows | ux-release-blocker |
| [#213334](https://github.com/openclaw/openclaw/issues/213334) | Update ownership detection fails for npm global → managed releases | **P0** | Windows | Regression |
| [#180508](https://github.com/openclaw/openclaw/issues/180508) | Inbound AVIF images not normalized like HEIC | **P0** | All | ux-release-blocker |

### P1 Issues (High Priority)

| Issue | Title | Severity | Impact | Fix PR? |
|-------|-------|----------|--------|---------|
| [#181120](https://github.com/openclaw/openclaw/issues/181120) | macOS Gateway unresponsive, main thread blocked on MessagePort | P1 | Crash-loop | No |
| [#179698](https://github.com/openclaw/openclaw/issues/179698) | Isolated cron rollovers pinned by usageFamilySessionIds | P1 | Session-state, data-loss | No |
| [#219387](https://github.com/openclaw/openclaw/issues/219387) | Background usage-refresh failures replace worker host | P1 | Message-loss | No |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Plugin loads recopy every package on Gateway main thread | P1 | Crash-loop | No |

### Key Regressions Reported

- **Windows Update Regression (#213334)**: npm global installations migrated to managed releases misclassified as unmanaged after upgrade.
- **Discord Components V2 (#165615)** (closed): Message edit cannot update Components V2 cards; Discord rejects content on IS_COMPONENTS_V2.
- **macOS Idle Skills Refresh (#192496)** (closed): Still re-enters at 19-20 agents on 2026.10.10 despite PR #170341.
- **Model Validation Failure (#182467)** (closed): `sessions_spawn` fails model validation in project-parent sessions.

### Platform-Specific Crashes

| Platform | Issue | Symptom |
|----------|-------|---------|
| **macOS** | #181120 | Gateway unresponsive, main thread blocked |
| **Windows** | #169844 | Gateway update hangs at "Activating" |
| **Windows** | #171831 | 2026.10.2 performance regression vs 2026.9.4 |
| **ARM64** | #192547 | Startup OOM before first model response |
| **Linux** | #182369 | Gateway RSS grows ~0.1 GiB/h off-heap |

---

## 6. Feature Requests & Roadmap Signals

### High-Engagement Feature Requests

| Issue | Title | Comments | Priority | Likelihood of Near-Term Inclusion |
|-------|-------|----------|----------|-----------------------------------|
| [#138990](https://github.com/openclaw/openclaw/issues/138990) | Enforceable checkpoints and bounded yields for foreground WebChat runs | 18 | P2 | **High** — directly addresses UX friction |
| [#140213](https://github.com/openclaw/openclaw/issues/140213) | Allow multiple policy aliases to resolve to one configured model | 14 | P3 | Medium — policy abstraction |
| [#151178](https://github.com/openclaw/openclaw/issues/151178) | Let Active Memory delegate escalation decisions to a plugin provider | 14 | P2 | Medium — plugin ecosystem |
| [#179685](https://github.com/openclaw/openclaw/issues/179685) | IMAP durable processing handoff and inspectable per-message outcomes | 12 | P2 | Medium — reliability extension |
| [#167341](https://github.com/openclaw/openclaw/issues/167341) | Let operators override user-facing copy for classified model-request failures | 11 | P2 | **High** — quick win for operators |
| [#59149](https://github.com/openclaw/openclaw/issues/59149) | Per-agent agentToAgent and session visibility scoping | 12 | P2 | Medium — multi-agent deployment need |
| [#181791](https://github.com/openclaw/openclaw/issues/181791) | Durable owner-native execution provenance for safe interruption recovery | 10 | P3 | Low — external Control Centre focus |
| [#184803](https://github.com/openclaw/openclaw/issues/184803) (closed) | Option to turn off/replace spoken task receipt on agent-consult calls | 14 | P3 | Implemented |

### Roadmap Signal Analysis

**Strong near-term signals:**
1. **Checkpoint/yield policy (#138990)** — Addresses long-running agent UX; aligns with the new "add a note when approving/denying" PR (#225450) pattern of improving agent-operator communication.
2. **Operator-facing error copy (#167341)** — Quick operator experience win; minimal complexity.
3. **SSH machine command integration (#225429)** — Active PR suggests infrastructure management features are in active development.

**Medium-term signals:**
- Multi-model policy aliases and Active Memory delegation suggest the team is investing in flexible deployment configurations.
- IMAP durable handoff indicates email integration is a priority for reliability-focused users.

---

## 7. User Feedback Summary

### Pain Points (Recurring Themes)

| Theme | Evidence | Severity |
|-------|----------|----------|
| **Memory constraints** | #192547 (ARM64), #182369 (RSS growth), #211588 (plugin loading) | High |
| **Platform instability** | macOS: #191944, #181120; Windows: #169844, #171831, #213334 | High |
| **Update/downtime friction** | #181662 (19-min downtime), #191855 (false EACCES) | Medium-High |
| **Cron reliability** | #179698 (disk reclaim), #217654 (delivery timing) | Medium |
| **Session state fragility** | #150635 (recall retention), #177210 (stale context), #172031 (projection invalidation) | Medium |
| **Message/delivery loss** | #183048 (Slack unknown_after_send), #219387 (worker host replacement) | Medium |

### Satisfying Use Cases

- **Talk real-time calls**: Community closed #184803 (spoken receipt toggle) — indicates active realtime voice usage.
- **Knowledge plugin**: Active development on consolidation scheduling (#224448) and cold recall coverage (#225495).
- **Multi-channel deployment**: Discord, Telegram, iMessage, WhatsApp, Matrix integrations all represented in issues — diverse channel ecosystem in production use.
- **CLI extensibility**: Multiple PRs improving automation ownership (#225267, #225290) and CLI run hooks (#225498).

### Dissatisfaction Indicators

- **Windows update UX**: Multiple P0/P1 Windows issues suggest frustration with update/install experience.
- **Disk budget never reclaiming (#179698)**: Users unable to manage storage growth despite configuration.
- **AVIF handling (#180508)**: Users expecting modern image format support hitting release-blocker severity.

---

## 8. Backlog Watch

### Long-Unanswered Important Issues

| Issue | Title | Age | Comments | Status | Needed Action |
|-------|-------|-----|----------|--------|---------------|
| [#164294](https://github.com/openclaw/openclaw/issues/164294) | WAL auto-checkpoint never completes | ~75 days | 47 | Open, needs-maintainer-review | **Maintainer investigation needed** |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) | Recall retention evicts entries nightly | ~91 days | 36 | Open, source-repro | Maintainer review |
| [#165663](https://github.com/openclaw/openclaw/issues/165663) | Gateway workers not cleaned up | ~73 days | 10 | Open, needs-info | More diagnostics |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) | Enforceable checkpoints for WebChat | ~103 days | 18 | Open, needs-product-decision | **Product decision needed** |
| [#59149](https://github.com/openclaw/openclaw/issues/59149) | Per-agent visibility scoping | ~260 days | 12 | Open, needs-product-decision | **Product decision needed** |

### Issues Needing Maintainer Decision

| Issue | Title | Theme | Blocking |
|-------|-------|-------|----------|
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | Tasks ledger no cost attribution for delegated ACP runs | Cost tracking | Feature clarity |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) | Cron jobs cannot end: no --until / --max-runs | Scheduler | Feature scope |
| [#167609](https://github.com/openclaw/openclaw/issues/167609) | Code Mode TypeErrors indistinguishable from host failures | Error classification | UX design |
| [#184894](https://github.com/openclaw/openclaw/issues/184894) | Codebase audit lower-severity findings | Security | Audit review |

### PRs Stalled / Awaiting Action

| PR | Title | Status | Bottleneck |
|----|-------|--------|------------|
| [#225267](https://github.com/openclaw/openclaw/pull/225267) | Let owners run/edit automations without admin | Waiting on author | Compatibility risk flagged |
| [#225377](https://github.com/openclaw/openclaw/pull/225377) | Scheduled automations publish and get result in same turn | Ready for review | — |
| [#225429](https://github.com/openclaw/openclaw/pull/225429) | Run command on saved SSH machine | Ready for review | Security-sensitive |
| [#225450](https://github.com/openclaw/openclaw/pull/225450) | Add note when approving/denying command | Ready for review | Security-sensitive |

---

## Summary Assessment

| Dimension | Status | Notes |
|-----------|--------|-------|
| **Releases** | ✅ Healthy | Two releases in 48h with meaningful improvements |
| **Activity** | ✅ High | 500 Issues + 500 PRs updated in 24h |
| **Bug Backlog** | ⚠️ Concerning | 4 P0/P1 issues open, including 2 ux-release-blockers |
| **Platform Quality** | ⚠️ Needs attention | macOS and Windows have active crash loops |
| **Memory/Performance** | ⚠️ Needs attention | ARM64 and constrained environment issues |
| **Community Engagement** | ✅ Strong | 49 contributors, active discussion |
| **Maintainer Response** | ⚠️ Some backlog | Several long-running issues need decisions |

**Recommended Focus Areas:**
1. Prioritize resolution of Windows update hang (#169844) and AVIF normalization (#180508) for release stability.
2. Address macOS Gateway unresponsiveness (#181120) — active crash loop.
3. Investigate WAL checkpoint blocking (#164294) — data integrity concern.
4. Reduce plugin loading overhead (#211588) — impacts ARM64 viability.

---

## Cross-Ecosystem Comparison

<think>The user wants a comprehensive cross-project comparison report covering OpenClaw, Hermes Agent, IronClaw, QwenPaw, and ZeroClaw based on the individual project digests I just created. Let me analyze all five projects and create a structured comparison report.

Let me compile the key data points:

**OpenClaw (github.com/openclaw/openclaw)**
- Issues updated (24h): 500 (256 open, 244 closed)
- PRs updated (24h): 500 (272 open, 228 merged/closed)
- Releases: 2 releases (v2026.12.15-beta.2, v2026.12.13)


- Health: ⚠️ Concerning (4 P0/P1 issues, platform instability)
- Activity: Very high
- 49 contributors in last release cycle

**Hermes Agent (github.com/nousresearch/hermes-agent)**
- Issues updated (24h): 50 (49 open, 1 closed)
- PRs updated (24h): 50 (26 open, 24 merged/closed)
- Releases: 4 (v1.0.5, v1.0.6, 2 canary builds)
- Health: ✅ Healthy but intense
- Activity: High
- Focus: Desktop UX, macOS GIL

, multi-profile management

**IronClaw (github.com/nearai/ironclaw)**
- Issues updated (24h): 1 (1 open, 0 closed)
- PRs updated (24h): 0 (0 open, 0 merged/closed)
- Releases: 0
- Health: 🟡 Moderate
- Activity: Low (planning phase)
- Focus: Pluggable memory architecture

**QwenPaw (github.com/agentscope-ai/QwenPaw)**
- Issues updated (24h): 31 (21 open, 10 closed)
- PRs updated (24h): 41 (24 open, 17 merged/closed)
- Releases: 0
- Health: ⚠️ Bug-heavy (CJK token issues, Hub regressions, Desktop cold-start)
- Activity: Very high
- Focus: Desktop stability, memory reliability, Hub 2

**ZeroClaw (github.com/zeroclaw-labs/zeroclaw)**
- Issues updated (24h): 21 (20 open, 1 closed)
- PRs updated (24h): 50 (45 open, 5 merged/closed)
- Releases: 0
- Health: ⚠️ Critical bugs (S0 data loss, S1 regressions)
- Activity: High (feature-driven)
- Focus: Goal framework, memory system, OIDC security

Now I'm structuring this into a comprehensive report that covers the ecosystem overview, activity comparison, OpenClaw's competitive position, shared technical priorities, differentiation strategy, community momentum, and emerging trend signals.
</think>


# Personal AI Assistant & Agent Open-Source Ecosystem: Cross-Project Comparison Report

**Date:** 2026-12-17  
**Scope:** OpenClaw · Hermes Agent · IronClaw · QwenPaw · ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant and agent open-source ecosystem is in a **high-velocity, architectural differentiation phase**. Five active projects analyzed here collectively processed over 600 issues and 640 pull requests in a single 24-hour window — a signal that the field is moving from proof-of-concept toward production-grade, multi-surface deployment. The dominant tensions across the ecosystem are consistent: **memory reliability vs. context budget constraints**, **platform-specific stability** (especially macOS and Windows), **multi-channel/multi-modal reach**, and **user trust in agent interruptibility and data ownership**. No single project has converged on a dominant architecture; instead, the ecosystem is bifurcating between **hub-centric CLI platforms** (OpenClaw, QwenPaw, ZeroClaw) that prioritize extensibility and self-hosting, and **desktop-native clients** (Hermes Agent) that prioritize UI polish and immediate usability. IronClaw represents the quietest end of the spectrum — a nascent architecture focused on memory pluggability rather than breadth.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Releases (24h) | Activity Tier | Health Score |
|---|---|---|---|---|---|
| **OpenClaw** | 500 (256 open / 244 closed) | 500 (272 open / 228 merged) | **2** (v2026.12.13, v2026.12.15-beta.2) | 🔴 Very High | ⚠️ Concerning |
| **Hermes Agent** | 50 (49 open / 1 closed) | 50 (26 open / 24 merged) | **4** (v1.0.5, v1.0.6, 2 canary) | 🟠 High | ✅ Healthy but intense |
| **QwenPaw** | 31 (21 open / 10 closed) | 41 (24 open / 17 merged) | 0 | 🟠 High | ⚠️ Bug-heavy |
| **ZeroClaw** | 21 (20 open / 1 closed) | 50 (45 open / 5 merged) | 0 | 🟠 High | ⚠️ Critical bugs present |
| **IronClaw** | 1 (1 open / 0 closed) | 0 (0 open / 0 merged) | 0 | 🟡 Low | 🟡 Moderate |

**Key observations:**

- **OpenClaw** dominates raw volume by an order of magnitude, with activity levels comparable to major open-source infrastructure projects. This reflects both its maturity and a large contributor base (49 contributors in the last release cycle alone).
- **QwenPaw** and **ZeroClaw** show a pattern of high PR backlog (45–24 open PRs, vs. 5–17 merged) suggesting a **merge bottleneck** or rapid incoming contribution velocity exceeding review capacity.
- **IronClaw** is effectively in a dormant state for community activity, with one tracked feature (pluggable memory over MCP) in draft status. It is not competing on feature velocity.
- **Hermes Agent** shows the healthiest release cadence relative to activity (4 releases, 24 merged PRs), indicating disciplined iteration management.

---

## 3. OpenClaw's Position

### Advantages vs. Peers

| Dimension | OpenClaw's Position | Peer Comparison |
|-----------|---------------------|-----------------|
| **Contributor scale** | 49 contributors per release cycle | Closest peer: Hermes Agent (active but smaller core team) |
| **Release cadence** | 2 releases in 48 hours | Only Hermes Agent matches with 4 releases in 24h |
| **Platform breadth** | macOS, Windows, Linux, ARM64 all tracked | QwenPaw focused on Desktop/Hub; Hermes Agent on Desktop/mobile |
| **Channel ecosystem** | Discord, Telegram, iMessage, WhatsApp, Matrix, Signal, SMS | QwenPaw and ZeroClaw have fewer channel integrations |
| **Documentation** | Dual-format release notes (docs.openclaw.ai) | Most mature documentation practice in the cohort |
| **Enterprise signals** | Gateway multi-tenant, named sessions, ownership model | ZeroClaw and Hermes Agent have emerging enterprise features |

### Technical Approach Differences

OpenClaw differentiates through a **gateway-centric, multi-tenant architecture** where a persistent Gateway process manages all agent sessions, channel connections, and scheduled jobs. This contrasts with:

- **Hermes Agent's** desktop-native, profile-per-user model where each profile runs its own gateway instance, leading to the GIL-starvation issues with 15+ profiles.
- **QwenPaw's** hub-and-runtime model with Docker provisioning and a separate Console UI layer.
- **ZeroClaw's** Goal-framework-driven architecture with explicit task fencing and sandboxed tool execution.
- **IronClaw's** provider-based memory abstraction, which is conceptually the inverse — IronClaw externalizes memory, while OpenClaw internalizes it within the Gateway.

### Community Size

OpenClaw has the largest absolute community footprint: 500 issues/PRs updated daily, 49 contributors per release, and the highest volume of community-reported bugs and feature requests. This is both a strength (rich ecosystem, fast issue discovery) and a pressure (4 P0/P1 release blockers simultaneously active).

---

## 4. Shared Technical Focus Areas

The following requirements emerge across **three or more projects**, indicating genuine ecosystem-wide technical challenges:

### Memory & Context Management

| Project | Specific Issue | Priority |
|---------|----------------|----------|
| **OpenClaw** | Short-term recall retention evicts entries nightly (#150635) | P2 |
| **OpenClaw** | WAL auto-checkpoint never completes → data integrity risk (#164294) | P2 |
| **QwenPaw** | Reference-counted archival for long-term memory with TTL/decay (#8882) | Feature |
| **QwenPaw** | CJK token undercount → context explosion (5–7× multiplier, #9295) | 🔴 Critical |
| **QwenPaw** | Compact trigger undercounts CJK-heavy context (#9295) | 🔴 Critical |
| **QwenPaw** | Memory index maintenance needs single-flight concurrency (#9313) | Medium |
| **ZeroClaw** | `memory clear` empties SQLite but `memory reindex` restores entries (#13379) | S2 |
| **ZeroClaw** | Qdrant update race condition → data loss (#13377) | **S0** |
| **IronClaw** | Pluggable memory over MCP architecture (#7664) | Enhancement |

**Pattern:** Every project with a memory subsystem is struggling with the same fundamental tensions: **how to manage finite context budgets over long conversations**, **how to ensure memory operations are atomic and recoverable**, and **how to handle multilingual token accounting accurately**. This is the ecosystem's most critical shared technical debt.

### Platform Stability (macOS & Windows)

| Project | Platform | Issue |
|---------|----------|-------|
| **OpenClaw** | macOS | Gateway unresponsive, main thread blocked (#181120) |
| **OpenClaw** | macOS | Gateway stop/stop --force fails (#191944) |
| **OpenClaw** | Windows | Update ownership detection regression (#213334) |
| **OpenClaw** | Windows | Gateway update hangs at "Activating" (#169844) |
| **Hermes Agent** | macOS | GIL-starved event loop with 15+ profiles (#153727) |
| **QwenPaw** | Windows | Synchronous calls freeze event loop (#7363) — **FIXED** |
| **QwenPaw** | Windows | WebView2 crashes, 11s cold-start hang (#8115) — **FIXED** |

**Pattern:** macOS is the most problematic platform across the ecosystem, with threading/GIL issues (Hermes Agent) and process lifecycle issues (OpenClaw) both unresolved. Windows issues are more concentrated in update and cold-start scenarios, which QwenPaw has already addressed. This suggests macOS-specific tooling (Apple Silicon threading models, process ancestry inspection) is a shared gap.

### Agent Interruptibility & Task Safety

| Project | Issue |
|---------|-------|
| **OpenClaw** | Incognito drafts not recoverable during updates (#225028) |
| **ZeroClaw** | Stopping agent mid-work erases tool calls and thinking (#8794) — 5+ months unresolved |
| **QwenPaw** | Sending message during turn-startup shows "no_active_turn" toast with no steer fallback (#9303) |
| **OpenClaw** | Enforceable checkpoints and bounded yields for foreground WebChat runs (#138990) |
| **ZeroClaw** | Goal framework fence enforcement (proposals 8–9/12 in progress) |

**Pattern:** The ability to safely interrupt, inspect, and resume agent work is a universal requirement that no project has fully solved. ZeroClaw's Goal framework represents the most structured approach, while OpenClaw is tracking it as a P2 enhancement.

### Multi-Model & Provider Abstraction

| Project | Need |
|---------|------|
| **OpenClaw** | Policy aliases for multiple models (#140213), model validation failure in project-parent sessions (#182467) |
| **QwenPaw** | DeepSeek V4 Flash support (1M-token window, #7794) — **merged** |
| **QwenPaw** | SiliconFlow `pk-` API key format support (#9269) — open fix |
| **QwenPaw** | OpenAI Responses API续传 for bandwidth-saving session resumption (#9117) |
| **ZeroClaw** | Gemini top-level tool arguments silently discarded (#13458) — S1 bug |
| **Hermes Agent** | MiniMax M4 adaptive thinking effort never sent; model absent from vision metadata cache (#171419) |

**Pattern:** Multi-provider deployments are the norm, not the exception. Every project faces model-specific quirks (Gemini argument nesting, SiliconFlow key formats, MiniMax effort parameters) that require provider-specific handling code. The ecosystem needs a shared model compatibility matrix.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw | IronClaw |
|-----------|----------|--------------|---------|----------|----------|
| **Primary surface** | Gateway + Web UI | Desktop native | CLI + Hub + Console | CLI + Web dashboard | Core library |
| **Target user** | Self-hosters, enterprises, ops teams | End-user desktop | DevOps, enterprises | Developers, power users | Plugin developers |
| **Architecture** | Gateway-centric, multi-tenant, channel-aggregated | Profile-per-user, Desktop-native | Hub/runtime separation, Docker provisioning | Goal-framework-driven, sandboxed tools | Provider-based memory abstraction |
| **Key differentiator** | Named sessions, scheduled jobs, multi-channel | Mobile push, multi-profile, Slack-first | Local model support (llama.cpp), Hub provisioning | Goal/task fencing, OIDC daemon tokens | Pluggable memory via MCP |
| **Maturity** | Mature, stable-ish with regressions | Maturing, Desktop redesign pain | Maturing, Hub upgrade regressions | Early, architectural features | Nascent |
| **Mobile support** | Via channels | Hermes Mobile + GPT-Live | Limited | None | None |
| **Enterprise signals** | Ownership model, admin controls, named sessions | Team Gateway, relay-mode | Docker + GPU passthrough, Hub | OIDC token refresh, daemon-held grants | None yet |

**Key insight:** The ecosystem is bifurcating along the **deployment model** axis. OpenClaw, QwenPaw, and ZeroClaw are optimized for **server/self-hosted** deployment with CLI and web interfaces. Hermes Agent is optimized for **desktop-first, user-owned** deployment. IronClaw is not yet a user-facing product — it is an architectural component for other systems.

---

## 6. Community Momentum & Maturity

### Activity Tiers

**🔴 Tier 1 — Rapid Iteration, High Scale**  
`OpenClaw` — 500 issues/PRs daily. Mature codebase with active regressions. Large contributor base. Ships releases frequently. The project is healthy but under pressure from its own complexity.

**🟠 Tier 2 — Active Development, Feature-Driven**  
`Hermes Agent` — 50/50 split. Strong release cadence (4 releases/day). Active Desktop redesign work. Mobile clients in development. High community engagement per PR.

`QwenPaw` — 31/41 activity. Large PR backlog (24 open) suggests review bottleneck. Multiple regressions from Hub 2.3.0 upgrade need attention. Desktop cold-start fixes just merged.

`ZeroClaw` — 21/50 activity. 45 open PRs vs. 5 merged — severe merge bottleneck. Active development on Goal framework, Hindsight memory, and OIDC security. High architectural ambition but limited community review bandwidth.

**🟡 Tier 3 — Planning / Nascent**  
`IronClaw` — 1 issue, 0 PRs. No active development. Project is in an architectural planning phase for pluggable memory. Not a competing product in the near term.

### Stabilizing vs. Iterating Projects

| Project | Phase | Evidence |
|---------|-------|---------|
| **Hermes Agent** | **Stabilizing** | Active regression tracker (#163051), focused bug-squash, Desktop redesign in review since 2026-12-02 |
| **QwenPaw** | **Iterating under pressure** | Large PR queue, Hub 2.3.0 regressions, new critical bugs (CJK token counting) |
| **OpenClaw** | **Iterating** | Two releases in 48h, 4 P0/P1 blockers, but maintainer cadence is high |
| **ZeroClaw** | **Architectural build-out** | Goal framework proposals (8–9/12), Hindsight memory, OIDC — all large features in parallel |
| **IronClaw** | **Planning** | Single tracking issue, no active code development |

---

## 7. Trend Signals

The following signals emerge from cross-project community feedback and are relevant for AI agent developers evaluating this ecosystem:

### 7.1 Memory Architecture Is the Core Battleground

Every project is independently solving the same problem: **how to maintain agent memory over arbitrarily long sessions within bounded context windows**. No shared solution exists. OpenClaw uses recall/retention mechanisms, QwenPaw is implementing TTL/decay via Hindsight, ZeroClaw is building category/namespace isolation, and IronClaw is designing a pluggable MCP-based provider interface. **Developers building on top of these systems should expect significant API changes as memory architectures mature.** Interoperability via MCP (Model Context Protocol) is emerging as a potential convergence point — IronClaw's approach of binding memory via MCP could become a standard pattern if adopted.

### 7.2 Desktop Clients Are Maturing Rapidly, But macOS Is the Weakest Link

Both Hermes Agent and QwenPaw have significant macOS-specific stability issues (GIL starvation, process lifecycle failures) that are unresolved. This suggests the macOS Desktop client surface is the most technically challenging cross-platform target, and teams investing in it should budget for platform-specific engineering. Windows Desktop stability is improving faster (QwenPaw's cold-start and WebView issues are resolved).

### 7.3 Enterprise Features Are Converging

The following enterprise capabilities appear independently across multiple projects, suggesting they are market requirements rather than differentiators:

- **OIDC/OAuth token management** — OpenClaw (ownership model), ZeroClaw (OIDC daemon tokens, #13462), Hermes Agent (Team Gateway relay)
- **Multi-tenant / multi-profile isolation** — Hermes Agent (15+ profile scenarios), OpenClaw (named sessions), QwenPaw (Hub multi-agent)
- **CLI-level admin controls** — OpenClaw (owners can run/edit automations without admin), ZeroClaw (shell policy, sandboxed tools)
- **Audit/provenance trails** — OpenClaw (usage logs, scheduled job result reporting), ZeroClaw (Goal framework execution provenance)

**Developers targeting enterprise deployments should prioritize these capabilities as table stakes.**

### 7.4 Multilingual Context Management Is Broken

QwenPaw's CJK token undercounting issue (#9295) — where a 42-message session inflated to 3.49M tokens due to 5–7× multiplier on CJK text — is a representative symptom of a systematic ecosystem gap. Token counting libraries often underestimate CJK, Thai, Arabic, and Korean character sequences. This affects **every project** to some degree (OpenClaw's compact trigger, ZeroClaw's context compaction). Projects deploying in non-English markets should validate token counting against their target languages.

### 7.5 Hub/Provisioner Upgrade Paths Are High-Risk

QwenPaw's Hub 2.3.0 upgrade generated 3 simultaneous regressions (GPU config rejection, backend catalog 404s, runtime workspace recreation). This pattern — where a hub/provisioning layer upgrade breaks existing deployments — is a common architectural risk for projects with stateful provisioning. ZeroClaw's runtime decoupling efforts (PR #13422) and OpenClaw's Gateway update handling issues both reflect this category of risk. **Organizations using these tools in production should maintain frozen release pins and test hub upgrades in staging.**

### 7.6 The Agent Interruptibility Gap

No project has fully solved safe, state-preserving agent interruption. This is increasingly critical as agents are deployed in production workflows where human oversight requires the ability to stop, inspect, modify, and resume agent tasks without losing work product. ZeroClaw's Goal framework with explicit task fencing (proposals 8–9/12) is the most sophisticated approach to this problem, but it is not yet complete. **This is the highest-value unsolved UX problem in the ecosystem and represents a significant opportunity for differentiation.**

### 7.7 Mobile Is an Emerging Tier

Hermes Agent is the only project with dedicated mobile clients (Hermes Mobile iOS, GPT-Live integration). QwenPaw has community requests for mobile support (#7976) but no active development. OpenClaw achieves mobile reach through channel integrations (Signal, SMS, WhatsApp). **Mobile as a first-class deployment surface is still nascent across the ecosystem**, but Hermes Agent's activity in this space (push notifications, Tailscale Serve, iOS App Store/TestFlight dual distribution) suggests it will become a competitive dimension.

---

*Report compiled from 2026-12-17 community digest data across five open-source personal AI assistant and agent projects. Activity metrics reflect GitHub issue and pull request updates within the 24-hour window ending 2026-12-17. Health assessments are based on bug severity, release cadence, and maintainer response patterns.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>Let me analyze the GitHub data for Hermes Agent and create a structured project digest for 2026-12-17.

First, let me identify key metrics:
- Issues updated in last 24h: 50 (open/active: 49, closed: 1)
- PRs updated in last 24h: 50 (open: 26, merged/closed: 24)
- New releases: 4

Latest Releases:
1. v1.0.6 - Hermes Agent v1.0.6 (with canary build)
2. v1.0.5 - Hermes Agent v1.0.5 (patch release with 358 PRs)
3. Two canary builds

Let me structure the digest properly.
</think>


# Hermes Agent Project Digest — 2026-12-17

---

## 1. Today's Overview

Hermes Agent is experiencing **high-velocity development** on December 17, 2026, with 50 issues and 50 PRs updated in the last 24 hours — a pace indicating an active sprint toward the v1.1.0 milestone. Four releases dropped today (v1.0.5, v1.0.6, and two canary builds), and 24 PRs were merged or closed. The community is deeply engaged around Desktop UX regressions from the recent redesign, macOS GIL performance issues in the multiplexed gateway, and multi-profile management edge cases. Overall project health is **positive but intense** — the release cadence is fast, bug volume is elevated (especially P2s), and the maintainers are actively merging fixes and features in parallel.

---

## 2. Releases

### v1.0.6 — Hermes Agent (2026-12-16)
> Full release notes in [Release #171463-series](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.6)

**Key changes:**
- **Mobile push notifications on Hermes Cloud**: Fixed an issue where pairing could succeed while Team Gateway left push notifications disconnected. Restarting the gateway no longer drops the relay-mode notification state.
- **Canary build available**: `canary.20261216T232433Z-v1.0.6` published for early adopters.

### v1.0.5 — Hermes Agent (2026-12-16)
> [Release v1.0.5](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.5)

**Key changes:**
- **Rollup patch**: Incorporates **358 PRs merged since v1.0.4** across the CLI, desktop apps, Microsoft Store, Docker, and Hermes Cloud.
- Full curated release notes deferred to v1.1.0.

### Canary Builds
| Build | Date | Notes |
|---|---|---|
| `canary.20261216T232433Z-v1.0.6` | 2026-12-16 | Bundled with v1.0.6 |
| `canary.20261216T064443Z-v1.0.4` | 2026-12-16 | Pre-v1.0.5 canary |

**Migration notes:** No breaking changes reported in v1.0.5 or v1.0.6. Users on v1.0.4 or earlier are encouraged to upgrade to capture the 358-PR rollup and push notification fixes.

---

## 3. Project Progress

### Merged / Closed PRs (24 total)

| PR | Type | Area | Summary |
|---|---|---|---|
| [#171457](https://github.com/NousResearch/hermes-agent/pull/171457) | Feature | Slack | Slack lifecycle reactions now configurable; default ack changed from `:eyes:` to `:robot_face:` |
| [#171341](https://github.com/NousResearch/hermes-agent/pull/171341) | Security | Profiles | Fixed CodeQL #2648 — trailing newline in profile IDs now rejected to prevent command injection |
| [#171453](https://github.com/NousResearch/hermes-agent/pull/171453) | Chore | JS/Formatting | Auto-fix lint/format PR from `hermes-seaeye[bot]` (auto-merged) |
| [#152525](https://github.com/NousResearch/hermes-agent/pull/152525) | Feature | Plugins/Terminal | Added **looprunner** plugin — autonomous QA loop runner for repositories |

### Open PRs Advancing (26 open)

| PR | Type | Priority | Summary |
|---|---|---|---|
| [#171463](https://github.com/NousResearch/hermes-agent/pull/171463) | Feature | P3 | Background PTY jobs that stop at `[y/N]` prompts now wake the agent instead of stalling (inspired by Muse Code) |
| [#171464](https://github.com/NousResearch/hermes-agent/pull/171464) | Bug Fix | — | `read_file` no longer reports changed content as unchanged on re-read loops |
| [#171432](https://github.com/NousResearch/hermes-agent/pull/171432) | Bug Fix | P2 | Desktop transcript no longer freezes while a run's layout settles |
| [#171393](https://github.com/NousResearch/hermes-agent/pull/171393) | Feature | P3 | Desktop routine history now marks entries "From Run now" when a scheduled run and manual trigger overlap |
| [#171354](https://github.com/NousResearch/hermes-agent/pull/171354) | Feature | P3 | Import memory/assistant preferences across agents in Desktop Settings |
| [#171461](https://github.com/NousResearch/hermes-agent/pull/171461) | Chore | — | Bumped `google` plugin from 1.1.0 → 1.1.1 (expired-session fix) |
| [#171239](https://github.com/NousResearch/hermes-agent/pull/171239) | Feature | P3 | WhatsApp bridge now supports reacting to messages |
| [#154605](https://github.com/NousResearch/hermes-agent/pull/154605) | Bug Fix | P2 | Restored Edit/Steer controls on queued messages in Desktop and Ink TUI |
| [#170898](https://github.com/NousResearch/hermes-agent/pull/170898) | Feature | P3 | Desktop project instructions dialog shows which rules apply and file priority |
| [#168906](https://github.com/NousResearch/hermes-agent/pull/168906) | Plugin | P3 | Added **ContactDrive** CRM to the plugin catalog |
| [#171084](https://github.com/NousResearch/hermes-agent/pull/171084) | Security | P3 | A2A card RPC paths and tenants now bound to peer origin (prevents redirect-based token leakage) |
| [#171421](https://github.com/NousResearch/hermes-agent/pull/171421) | Feature | P3 | Subagent batch queuing without raising concurrency limit; Desktop shows queue depth |
| [#171455](https://github.com/NousResearch/hermes-agent/pull/171455) | Security/Bug | P3 | Kanban worktree targets anchored on lexical repo when `.worktrees` is a symlink |
| [#171452](https://github.com/NousResearch/hermes-agent/pull/171452) | Bug Fix | P3 | Desktop profile deletion stays on local device even when primary connection is remote |
| [#171407](https://github.com/NousResearch/hermes-agent/pull/171407) | Bug Fix | P2 | Telegram `ProxyError` now classified as `UNSENT` (matches other network error handling) |
| [#171456](https://github.com/NousResearch/hermes-agent/pull/171456) | Chore | P3 | Updated `while` plugin catalog entry to 1.2.0 |

---

## 4. Community Hot Topics

### Most Active Issues (by comment count)

| Issue | Comments | 👍 | Priority | Topic |
|---|---|---|---|---|
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) | **19** | 4 | P2 | **Desktop redesign tracker** — bugs, UX problems and regressions since #152168 (merged 2026-12-02) |
| [#153727](https://github.com/NousResearch/hermes-agent/issues/153727) | **13** | 0 | P2 | **GIL-starved gateway event loop** on macOS with 15 profiles (69–84% time in `take_gil`); causes watchdog exits and 30s session resume timeouts |
| [#171167](https://github.com/NousResearch/hermes-agent/issues/171167) | **7** | 0 | P3 | iOS GPT-Live with ChatGPT sign-in: audio works but no agent handoff |
| [#46337](https://github.com/NousResearch/hermes-agent/issues/46337) | **6** | 0 | P3 | Feature: UI for custom local STT/TTS and media generation providers in Desktop |
| [#141822](https://github.com/NousResearch/hermes-agent/issues/141822) | **6** | 0 | P2 | Human messages starve behind internal background-process wakes on Discord |

**Hot Topic Analysis:**
- **#163051 (Desktop redesign regressions)** is the top community concern — the December 2nd Desktop redesign introduced multiple regressions, and the tracker has grown to 19 comments with 4 👍, indicating broad user impact. The issue is actively maintained and represents a significant quality risk for the Desktop surface.
- **#153727 (GIL starvation)** signals a performance regression for power users with many profiles on macOS. The deep technical detail (69–84% GIL time, watchdog exit 75) suggests this affects professional workflows.
- **#46337 (Custom STT/TTS UI)** reflects demand for local AI provider flexibility — users want to configure self-hosted speech and media generation without CLI-only workarounds.

### Most Active PRs

| PR | Comments | Topic |
|---|---|---|
| [#171463](https://github.com/NousResearch/hermes-agent/pull/171463) | — | Background PTY interactive prompts now handled gracefully |
| [#171464](https://github.com/NousResearch/hermes-agent/pull/171464) | — | `read_file` re-read loop fix |
| [#171432](https://github.com/NousResearch/hermes-agent/pull/171432) | — | Desktop transcript scroll freeze fix |

---

## 5. Bugs & Stability

### P2 Bugs (High Priority — Active)

| Issue | Component | Severity | Summary | Fix PR? |
|---|---|---|---|---|
| [#153727](https://github.com/NousResearch/hermes-agent/issues/153727) | Gateway, macOS | P2 | GIL-starved event loop with 15 profiles → watchdog exits, 30s timeouts | No |
| [#141822](https://github.com/NousResearch/hermes-agent/issues/141822) | Gateway, Discord | P2 | Human messages starve behind internal wakes; depth-cap requeue drops messages | No |
| [#168807](https://github.com/NousResearch/hermes-agent/issues/168807) | CLI, Gateway | P2 | `gateway attach --start` on parked profile waits 67s deadline, then reports `starting`; causes load ≈10 with 25 parked profiles | No |
| [#167855](https://github.com/NousResearch/hermes-agent/issues/167855) | CLI | P2 | `hermes update` aborts on single hung git probe; no retry, no fallback | No |
| [#159035](https://github.com/NousResearch/hermes-agent/issues/159035) | CLI, Plugins | P2 | Ark tamper alarm loops forever after v0.23.3 update despite secret present in `.env` | No |
| [#120250](https://github.com/NousResearch/hermes-agent/issues/120250) | Tools | P2 | Cross-machine bot DMs reported as "may still be delivered" after expiration | No |
| [#171454](https://github.com/NousResearch/hermes-agent/issues/171454) | CLI, Cron | P2 | Kanban worktree cards never dispatch when `<repo>/.worktrees` is a symlink | [Yes (#171455)](https://github.com/NousResearch/hermes-agent/pull/171455) |
| [#162927](https://github.com/NousResearch/hermes-agent/issues/162927) | Tools, Profiles | P2 | Deleting last Bot-Mode profile silently removes `message_agent` from all remaining Bot Chats | No |
| [#171269](https://github.com/NousResearch/hermes-agent/issues/171269) | Mobile, Auth | P2 | Hermes Mobile iOS times out connecting to self-hosted gateway over Tailscale Serve (Safari works) | No |
| [#171284](https://github.com/NousResearch/hermes-agent/issues/171284) | Desktop, Tools | P2 | Bot relay: reply from cloud agent never returns to sender's gateway | No |
| [#170964](https://github.com/NousResearch/hermes-agent/issues/170964) | Tools, Skills | P2 | Skills hub bundle dropped when SKILL.md links to a plain directory (symlink guard false positive) | No |
| [#171419](https://github.com/NousResearch/hermes-agent/issues/171419) | Agent, Config | P2 | MiniMax M4: adaptive thinking `output_config.effort` never sent; model absent from vision metadata cache | No |
| [#171430](https://github.com/NousResearch/hermes-agent/issues/171430) | Mobile | P2 | Android Mobile shows every conversation unread on first open; 5–10 older ones left unread | No |
| [#171171](https://github.com/NousResearch/hermes-agent/issues/171171) | Mobile | P2 | iOS push notifications delivered twice after App Store install over TestFlight | No |

### Notable Fixes Landed

| Issue | Summary | PR |
|---|---|---|
| [#170703](https://github.com/NousResearch/hermes-agent/issues/170703) | Parked secondary profile breaks shared gateway connectivity in Desktop | Closed |
| [#171407](https://github.com/NousResearch/hermes-agent/issues/171407) | Telegram `ProxyError` classified as UNSENT | [#171407](https://github.com/NousResearch/hermes-agent/pull/171407) (open) |
| [#171432](https://github.com/NousResearch/hermes-agent/issues/171432) | Desktop transcript freeze fix | [#171432](https://github.com/NousResearch/hermes-agent/pull/171432) (open) |

**Stability Assessment:** Bug volume is **elevated** — 14+ P2 bugs are open, with only one (symlink worktree dispatch) having a ready fix PR. The Desktop redesign regressions (#163051), GIL starvation on macOS (#153727), and parked profile handling (#168807) are the most systemic risks. Mobile (both iOS and Android) has multiple P2 bugs filed today, suggesting increased mobile user activity post-1.0 release.

---

## 6. Feature Requests & Roadmap Signals

### Highlighted Feature Requests

| Issue | 👍 | Priority | Summary | Roadmap Signal |
|---|---|---|---|---|
| [#46337](https://github.com/NousResearch/hermes-agent/issues/46337) | 0 | P3 | **Custom Local STT/TTS & Media Provider UI** in Hermes Desktop settings | High user demand; gaps in Settings UX post-v0.16.0 redesign |
| [#167877](https://github.com/NousResearch/hermes-agent/issues/167877) | 0 | P3 | **Mobile dictation button** that records in background and transcribes into composer | iOS voice UX improvement; fills gap left by third-party keyboard dictation |
| [#103504](https://github.com/NousResearch/hermes-agent/issues/103504) | 1 | P3 | **CarPlay support** for iOS companion app (voice-based conversational apps) | iOS 26.4 supports this; timely request aligned with Apple's new API |
| [#171458](https://github.com/NousResearch/hermes-agent/issues/171458) | 0 | P3 | **Mobile usage board** with token/cost by provider over 24h/7d/30d windows | Mobile observability gap; complements existing CLI `hermes insights` |
| [#152373](https://github.com/NousResearch/hermes-agent/issues/152373) | 1 | P2 | **Memory providers need public `call_mcp`** — expose portable MCP servers read | Plugin ecosystem extensibility; addresses MCP integration gap |
| [#171421](https://github.com/NousResearch/hermes-agent/pull/171421) | 0 | P3 | **Queue larger subagent batches** without raising concurrency limit | In-flight PR — likely lands in next release |

**Roadmap Prediction:** Based on the PR queue and issue trends, the next release (likely v1.1.0) is shaping up to include: subagent batch queuing, Desktop project instructions UI, cross-agent memory import, WhatsApp reactions, background PTY prompt handling, and the Google plugin 1.1.1 fix. The CarPlay and mobile dictation requests signal growing mobile-first usage patterns that may influence a future mobile-focused release.

---

## 7. User Feedback Summary

### Pain Points

1. **Desktop Redesign Regressions (#163051):** Users are actively tracking 19 distinct regressions from the December 2nd redesign — scroll behavior, session management, and settings navigation are all affected. The active community participation (19 comments, ongoing updates) indicates this is the top user frustration right now.

2. **Multi-Profile Performance on macOS (#153727):** Power users running 15+ profiles experience gateway watchdog crashes and 30-second session resume timeouts. This is a blocker for professional/multi-tenant workflows.

3. **SSH Workspace Limitations (#171404):** SSH-workspace profiles cannot preview chat attachments (`/api/fs/download` returns 404 for files in `<profile home>/attachments/`). Affects remote team workflows.

4. **Mobile Read State Confusion (#171430):** Android users see every conversation marked unread on first open, with 5–10 older ones left permanently unread. This degrades mobile-first user trust in the sync mechanism.

5. **`hermes update` Network Fragility (#167855):** A single hung git probe aborts the entire update with no retry or fallback, causing update failures on flaky networks.

### Satisfaction Signals

- **v1.0.5 rollup (358 PRs)** was well-received as a comprehensive patch across CLI, desktop, Docker, and cloud surfaces.
- The **ContactDrive CRM plugin** addition and **looprunner** QA automation plugin signal a growing third-party ecosystem.
- Security fixes (CodeQL #2648, A2A origin binding) are being addressed proactively.

---

## 8. Backlog Watch

### Long-Unanswered / High-Impact Issues Needing Maintainer Attention

| Issue | Age | Priority | Summary | Status |
|---|---|---|---|---|
| [#153727](https://github.com/NousResearch/hermes-agent/issues/153727) | ~36 days | P2 | GIL starvation with 15 profiles on macOS | Open; needs root cause analysis |
| [#141822](https://github.com/NousResearch/hermes-agent/issues/141822) | ~58 days | P2 | Human messages starve behind internal wakes on Discord | Open; queue design issue |
| [#159035](https://github.com/NousResearch/hermes-agent/issues/159035) | ~25 days | P2 | Ark tamper alarm loops after v0.23.3 update | Open; regression since v0.23.0→v0.23.3 |
| [#120250](https://github.com/NousResearch/hermes-agent/issues/120250) | ~85 days | P2 | Cross-machine DMs reported as potentially delivered after expiry | Open; message delivery semantics issue |
| [#136583](https://github.com/NousResearch/hermes-agent/issues/136583) | ~67 days | P2 | Cost tracking ignores `/models` responses lacking 'pricing' key | Open; billing observability gap |
| [#158047](https://github.com/NousResearch/hermes-agent/issues/158047) | ~27 days | P2 | CLI startup takes 6–10s before any command runs | Open; `hermes_bootstrap` import overhead |
| [#99566](https://github.com/NousResearch/hermes-agent/issues/99566) | ~108 days | P2 | Project skills don't load in linked git worktrees of trusted repos | Open; trust-identity mismatch |
| [#103504](https://github.com/NousResearch/hermes-agent/issues/103504) | ~103 days | P3 | CarPlay support for iOS companion | Open; awaiting iOS 26.4 API timeline |
| [#46337](https://github.com/NousResearch/hermes-agent/issues/46337) | ~186 days | P3 | Custom STT/TTS/Media provider UI in Desktop | Open; long-standing Settings gap |

**Backlog Assessment:** The oldest P2 bugs (95–108 days) involve core trust/skill loading and cross-machine messaging semantics — these represent architectural concerns rather than quick fixes. The CLI startup latency issue (#158047, 27 days old) and GIL starvation (#153727, 36 days) are performance regressions that likely need significant profiling before a fix can be proposed. Maintainer review is recommended on #153727, #158047, and #141822 as they affect fundamental reliability and user experience.

---

*Digest generated from NousResearch/hermes-agent activity on 2026-12-17. All GitHub links reference the main repository.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

<think>The user wants me to generate a structured project digest for the IronClaw project (github.com/nearai/ironclaw) based on the provided GitHub data for the date 2026-12-17.

Let me analyze the data:

1. **Issues updated in last 24h**: 1 (open/active: 1, closed: 0)
2. **PRs updated in last 24h**: 0 (open: 0, merged/closed: 0)
3. **New releases**: 0
4. **Latest Releases**: None
5. **Latest Issues**: 1 item - Issue #7664 about "Pluggable memory over MCP"

The issue #7664 is about:
- Tracking issue for pluggable memory feature
- Making an external memory system bindable by configuration
- First consumer is Mnesis Core
- There's a draft PR #7661 for the provider crate `ironclaw_memory_mcp`

Let me structure this into the requested format with all 8 sections.

Since the data is very limited (only 1 active issue, no PRs, no releases), I need to be honest about the low activity level while still providing useful analysis based on the available data.
</think>


# IronClaw Project Digest

**Date:** 2026-12-17  
**Repository:** [nearai/ironclaw](https://github.com/nearai/ironclaw)

---

## 1. Today's Overview

IronClaw shows minimal activity on December 17, 2026, with only **1 open issue** receiving updates and **zero PR activity** in the past 24 hours. No new releases were published. The project's primary focus remains on the pluggable memory architecture, with Issue #7664 tracking progress toward integrating external memory providers via MCP (Model Context Protocol). The low activity metrics suggest the project is in a planning/stabilization phase rather than active feature development.

---

## 2. Releases

**No new releases** were published in the last 24 hours.

---

## 3. Project Progress

| Metric | Count |
|--------|-------|
| PRs Merged/Closed (24h) | 0 |
| PRs Opened (24h) | 0 |
| Issues Closed (24h) | 0 |

**Assessment:** No code contributions were merged today. The project appears to be in a review/planning state for the upcoming pluggable memory feature set.

---

## 4. Community Hot Topics

### Most Active Issue

| # | Title | Author | Comments | Reactions | Status |
|---|-------|--------|----------|-----------|--------|
| [#7664](https://github.com/nearai/ironclaw/issues/7664) | Pluggable memory over MCP: wire the provider, land Mnesis as first consumer, publish the contract | serrrfirat | 3 | 0 👍 | 🟢 OPEN |

**Analysis:** This issue represents a significant architectural enhancement aimed at making IronClaw's memory system externally configurable. The key deliverables include:

1. **`ironclaw_memory_mcp`** (PR #7661 - Draft): Provider crate that maps IronClaw memory to MCP interface
2. **First consumer:** Integration with [Mnesis Core](https://github.com/neo-sky/mnesis-core)
3. **Contract publication:** Standardizing the interface for future memory provider adoption

**Underlying Need:** Users and developers want flexibility in how AI agents store and retrieve memory/context across sessions, moving away from monolithic storage toward pluggable, potentially distributed memory backends.

---

## 5. Bugs & Stability

**No bug reports** were filed in the last 24 hours. The absence of crash reports or regressions suggests stable codebase health.

---

## 6. Feature Requests & Roadmap Signals

### Active Feature Request

**Issue #7664 - Pluggable Memory System**  
*Priority Indicator:* Enhancement (architecture-level)  
*Roadmap Signal:* 🔴 High Priority (tracked since August 2026, now active)

**Predicted Next Steps:**
- Merge of `ironclaw_memory_mcp` provider crate (PR #7661)
- Mnesis Core integration testing
- Contract/API documentation release
- Potential inclusion in next minor release

---

## 7. User Feedback Summary

Based on issue tracking patterns and feature discussions:

| Theme | Signal | Interpretation |
|-------|--------|----------------|
| **Extensibility** | Strong interest in pluggable architecture | Users want customization beyond built-in memory |
| **External Integrations** | Mnesis Core partnership | Community validating the MCP approach for memory |
| **Documentation Needs** | Contract publication pending | Clear API contracts needed for third-party providers |

**Pain Points Identified:**
- Current memory system may be tightly coupled, limiting deployment flexibility
- No standardized interface for alternative storage backends

---

## 8. Backlog Watch

### Issues Requiring Maintainer Attention

| Issue | Age | Status | Priority | Notes |
|-------|-----|--------|----------|-------|
| [#7664](https://github.com/nearai/ironclaw/issues/7664) | ~126 days | OPEN | Enhancement | Tracking pluggable memory; awaiting PR #7661 review |

**Recommendation:** Prioritize review of draft PR #7661 to advance the pluggable memory initiative. This blocking item has been in draft status and represents a significant architectural improvement.

---

## Summary Metrics

| Category | Value |
|----------|-------|
| Issues Active (24h) | 1 |
| PRs Merged (24h) | 0 |
| New Releases | 0 |
| Open Issues (Total) | 1 |
| Open PRs (Total) | 0 |

**Project Health:** 🟡 Moderate - Low short-term activity, but meaningful architectural work in progress.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>Let me analyze the GitHub data for QwenPaw (agentscope-ai/QwenPaw) for 2026-12-17 and create a structured project digest.

Key data points:
- Issues updated in last 24h: 31 (open/active: 21, closed: 10)
- PRs updated in last 24h: 41 (open: 24, merged/closed: 17)
- New releases: 0

Let me categorize and analyze the data:

**Today's Overview:**
- Very active day with 31 issues and 41 PRs updated
- No new releases
- Multiple critical bugs being addressed
- Good community engagement with several new contributors

**Releases:**
- None (no new releases today)

**Project Progress (PRs merged/closed):**
1. #8398 - fix(desktop): speed up cold start and recover frozen WebView
2. #7795 - fix(skills): expand multi-agent collaboration trigger keywords
3. #7794 - feat(providers): add DeepSeek V4 Flash capabilities
4. #9266 - fix(plugins): keep register() from changing the parsed plugin manifest
5. #8687 - docs(plugins): keep mutable plugin state in plugin-data, not the install directory

**Open PRs:**
- #9306 - fix(channels): classify outbound target and closed response handle errors
- #9307 - feat(local-models): upgrade llama.cpp to v1.1.1
- #9207 - feat(console): complete the background task lifecycle
- #9325 - fix(channels): honor thinking visibility for raw completed replies
- #9082 - feat(console): add welcome appearance settings page
- #9324 - fix(console): tolerate legacy backend catalog response
- #9269 - fix(providers): accept SiliconFlow pk API keys


- #9322 - fix(cli): verify QwenPaw identity before update
- #9321 - fix(console): keep file cards for batched edits
- #9313 - fix(memory): make memory index maintenance single-flight
- #9052 - fix(providers): recover streamed tool calls split across deltas
- #9309 - fix(channels): return replayable outbound targets and add prepare_replay
- #9197 - fix(media): handle Windows verbatim paths
- #9305 - fix(console): load plugins as they become ready during startup
- #9308 - fix(chats): preserve legacy transcript migration order

I'll highlight the most significant ongoing work across different components. The project is addressing critical infrastructure improvements in channels, console, and providers. Key focus areas include error handling, plugin management, and maintaining robust system interactions across various subsystems.

The development team is actively resolving complex technical challenges, with multiple PRs targeting specific architectural and operational improvements. These changes demonstrate a systematic approach to enhancing the QwenPaw project's reliability and flexibility.

Memory and context management emerge as prominent technical challenges, with multiple issues addressing long-term memory tracking, context window optimization, and reference-counted archival strategies. The team is tackling nuanced problems like token counting discrepancies and inefficient context handling.

Desktop client performance remains a critical concern, with ongoing efforts to resolve cold start delays and WebView instability. The development community is also addressing plugin ecosystem complexities, including dependency origin validation and runtime environment compatibility.

New feature development includes welcome appearance customization, API key acceptance improvements, and skill trigger expansion, reflecting a holistic approach to system enhancement.

Key stability challenges center on startup performance, WebView reliability, and MCP client connection timeouts, with several fixes targeting desktop and channel interaction improvements.

Recent PRs focus on critical system refinements: addressing outbound error classification, ensuring thinking visibility, and enhancing backend catalog response handling across different QwenPaw runtime versions.

The project demonstrates active development with multiple targeted fixes addressing complex interaction scenarios between desktop environments and backend services.
</think>


# QwenPaw Project Digest — 2026-12-17

## 1. Today's Overview

QwenPaw maintained exceptionally high development velocity on 2026-12-17, with **31 issues and 41 PRs** updated in the past 24 hours—a surge indicating either a targeted bug-squash sprint or end-of-quarter stabilization push. **No new releases** shipped, but **17 PRs** reached merged/closed state, with several addressing long-standing stability issues in the Desktop client and memory subsystem. Community engagement remained strong, with multiple first-time contributors and cross-component PRs touching channels, console, providers, and plugins. The project appears healthy but under pressure: the bug backlog is substantial (critical issues from August still closing), and several Hub 2.3.0 upgrade regressions surfaced, suggesting recent release compatibility work is still maturing.

## 2. Releases

**No new releases** published today. The most recent stable version remains **v2.3.1** (Docker image `agentscope/qwenpaw:v2.3.1`). Version **2.3.0.post1** continues to show upgrade-path regressions (see §5).

## 3. Project Progress

The following PRs advanced or closed today:

| PR | Author | Description | Impact |
|----|--------|-------------|--------|
| [#8398](https://github.com/agentscope-ai/QwenPaw/pull/8398) 🔒 Merged | jinglinpeng | `fix(desktop)`: speed up cold start, recover frozen WebView | **High** — addresses #8115 (11s splash hang, WebView2 death) |
| [#7794](https://github.com/agentscope-ai/QwenPaw/pull/7794) 🔒 Merged | lorenzozanee | `feat(providers)`: add DeepSeek V4 Flash capabilities (1M-token window) | Feature — new model support |
| [#7795](https://github.com/agentscope-ai/QwenPaw/pull/7795) 🔒 Merged | lorenzozanee | `fix(skills)`: expand multi-agent collaboration trigger keywords | UX — better skill selection |
| [#9266](https://github.com/agentscope-ai/QwenPaw/pull/9266) 🔒 Merged | pulkitchowdry | `fix(plugins)`: prevent `register()` from mutating parsed manifest | **Bug** — plugin reinstall/update failures |
| [#9307](https://github.com/agentscope-ai/QwenPaw/pull/9307) 📝 Open | Leirunlin | `feat(local-models)`: upgrade llama.cpp to v1.1.1 for Flash/Piccolo | Performance — Metal fix included |
| [#9306](https://github.com/agentscope-ai/QwenPaw/pull/9306) 📝 Open | hongxicheng | `fix(channels)`: classify outbound target errors across RPC | **Critical** — fixes infinite retry loops |
| [#9309](https://github.com/agentscope-ai/QwenPaw/pull/9309) 📝 Open | hongxicheng | `fix(channels)`: replayable outbound targets + `prepare_replay` | **Critical** — complements #9306 |
| [#9325](https://github.com/agentscope-ai/QwenPaw/pull/9325) 📝 Open | Minyaun | `fix(channels)`: honor thinking visibility for raw completed replies | **Bug** — SIP worker was reading reasoning as speech |
| [#9324](https://github.com/agentscope-ai/QwenPaw/pull/9324) 📝 Open | zhangkom | `fix(console)`: tolerate legacy backend catalog response | **Hub compatibility** — fixes #9316 |
| [#9322](https://github.com/agentscope-ai/QwenPaw/pull/9322) 📝 Open | lumpen-mya | `fix(cli)`: verify QwenPaw identity before `update` port check | **Bug** — false-positive port collision |
| [#9313](https://github.com/agentscope-ai/QwenPaw/pull/9313) 📝 Open | BeiMu-new | `fix(memory)`: make memory index maintenance single-flight | Concurrency — prevents double reindex |
| [#9308](https://github.com/agentscope-ai/QwenPaw/pull/9308) 📝 Open | zhangkom | `fix(chats)`: preserve legacy transcript migration order | Data integrity — fixes #9302 |
| [#9305](https://github.com/agentscope-ai/QwenPaw/pull/9305) 📝 Open | jinglinpeng | `fix(console)`: load plugins as they become ready during startup | **Bug** — blank plugin panels on cold start |
| [#9269](https://github.com/agentscope-ai/QwenPaw/pull/9269) 📝 Open | Minyaun | `fix(providers)`: accept SiliconFlow `pk-` API keys | **Bug** — new key format rejected |

**Notable:** PRs #9306 and #9309 form a two-part fix for Issue #9216 (outbound error misclassification causing infinite retry loops and unreplayable parked messages)—both are open and appear near-ready for merge. The Desktop cold-start fix (#8398) closing is significant given the months-long severity of #8115.

## 4. Community Hot Topics

### Most-Discussed Issues

1. **[#7363](https://github.com/agentscope-ai/QwenPaw/issues/7363)** — **Synchronous calls freeze the event loop; timeout never fires** (7 comments, CLOSED)  
   *Root cause*: Synchronous blocking in async event loop on Windows Desktop, causing 118–135s startup hangs and message-send freezes. Closed today—likely addressed by #8398.

2. **[#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882)** — **Reference-counted archival for long-term memory** (4 comments, OPEN)  
   *Signal*: Users report agents "keep forgetting" what matters while stale entries pile up. The distilled long-term memory lacks TTL, reference tracking, and decay mechanisms. This is a roadmap-level memory architecture proposal tied to the "Never forgets" promise in the README.

3. **[#9070](https://github.com/agentscope-ai/QwenPaw/issues/9070)** — **Isolate harness-generated files into `.qwenpaw/` folder** (3 comments, OPEN)  
   *Signal*: QwenPaw harness pollutes project roots with internal files; users want clean workspace separation. Common developer-ergonomics request.

4. **[#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295)** — **Compact trigger undercounts CJK-heavy context 5–7×** (2 comments, OPEN)  
   *Signal*: A 42-message session ballooned to 3.49M tokens (13× model window) due to token-counting bugs for CJK text, causing 68 consecutive request failures. Critical at scale for non-English deployments.

### Most-Discussed PRs

- **[#9207](https://github.com/agentscope-ai/QwenPaw/pull/9207)** — `feat(console)`: complete the background task lifecycle (XXXL size, 6 days in review)  
  This is a major architectural PR replacing module-level task dicts with persistent task objects—expected to stabilize all background job management in the console.

- **[#9082](https://github.com/agentscope-ai/QwenPaw/pull/9082)** — `feat(console)`: add welcome appearance settings page (Under Review)  
  User-facing customization requested in #8732; signals investment in onboarding/UI polish.

**Underlying needs signaled**: (a) Memory reliability and context management for long sessions, especially multilingual; (b) Desktop startup performance and WebView stability; (c) Clean project hygiene (harness file isolation, plugin state management); (d) Hub upgrade-path robustness.

## 5. Bugs & Stability

Ranked by severity based on user impact and scope:

| Severity | Issue | Description | Fix PR | Status |
|----------|-------|-------------|--------|--------|
| 🔴 Critical | [#9216](https://github.com/agentscope-ai/QwenPaw/issues/9216) | Outbound errors misclassified → infinite retry loops; parked messages unreplayable | [#9306](https://github.com/agentscope-ai/QwenPaw/pull/9306), [#9309](https://github.com/agentscope-ai/QwenPaw/pull/9309) | Open |
| 🔴 Critical | [#7363](https://github.com/agentscope-ai/QwenPaw/issues/7363) | Synchronous calls freeze event loop (Windows Desktop); timeout失效 | [#8398](https://github.com/agentscope-ai/QwenPaw/pull/8398) | **Merged** |
| 🔴 Critical | [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) | CJK token undercount → context explosion → 68 consecutive request failures | None | Open |
| 🟠 High | [#9310](https://github.com/agentscope-ai/QwenPaw/issues/9310) | MCP stdio first-connection timeout permanently disables client (no auto-retry) | None | Open |
| 🟠 High | [#9316](https://github.com/agentscope-ai/QwenPaw/issues/9316) | Hub 2.3.0 console calls `/api/agents/backends`; older runtimes return 404 | [#9324](https://github.com/agentscope-ai/QwenPaw/pull/9324) | Open |
| 🟠 High | [#9318](https://github.com/agentscope-ai/QwenPaw/issues/9318) | 2.3.0 rejects `runtime.docker.gpu` in hub.yaml, removes GPU passthrough | None | Open |
| 🟠 High | [#9319](https://github.com/agentscope-ai/QwenPaw/issues/9319) | Upgrading runtime image recreates `workspace/plugin_runtime`, PawApps fail | None | Open |
| 🟠 High | [#9320](https://github.com/agentscope-ai/QwenPaw/issues/9320) | `qwenpaw update` hard-codes port 8088 probe → false positives; uv venvs lack pip | [#9322](https://github.com/agentscope-ai/QwenPaw/pull/9322) | Open |
| 🟠 High | [#9265](https://github.com/agentscope-ai/QwenPaw/issues/9265) | Plugin reinstall/update fails with `DEPENDENCY_ORIGIN_INVALID` when tools have `config_fields` | [#9266](https://github.com/agentscope-ai/QwenPaw/pull/9266) | **Merged** |
| 🟡 Medium | [#9302](https://github.com/agentscope-ai/QwenPaw/issues/9302) | Legacy migration appends pre-retention history after recent turns → chat appears to end weeks ago | [#9308](https://github.com/agentscope-ai/QwenPaw/pull/9308) | Open |
| 🟡 Medium | [#7841](https://github.com/agentscope-ai/QwenPaw/issues/7841) | Desktop Console renders before backend ready → blank model/plugin panels | [#9305](https://github.com/agentscope-ai/QwenPaw/pull/9305) | Open |
| 🟡 Medium | [#9314](https://github.com/agentscope-ai/QwenPaw/issues/9314) | SiliconFlow new `pk-` API keys rejected as invalid before connection test | [#9269](https://github.com/agentscope-ai/QwenPaw/pull/9269) | Open |
| 🟡 Medium | [#9303](https://github.com/agentscope-ai/QwenPaw/issues/9303) | Sending message during turn-startup → raw "no_active_turn" toast; no steer fallback | None | Open |
| 🟡 Medium | [#9325](https://github.com/agentscope-ai/QwenPaw/issues/9325) | SIP channel speaks thinking content when `show_thinking=false` | [#9325](https://github.com/agentscope-ai/QwenPaw/pull/9325) | Open |

**Summary**: 2 critical bugs merged/fixed today; 3 critical/open; 7 high-severity issues active, 4 with open fix PRs. Hub 2.3.0 upgrade path is generating multiple regressions (GPU config, backend catalog, runtime workspace recreation) suggesting a compatibility testing gap.

## 6. Feature Requests & Roadmap Signals

| Request | Issue | Comments | Viability |
|---------|-------|----------|-----------|
| **Reference-counted long-term memory archival** with TTL and decay | [#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882) | 4 | **High** — directly addresses README promise; related to #7571 |
| **Official mobile app** (at minimum Android) | [#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976) | 3 | Medium — community demand exists; requires dedicated maintenance |
| **OpenAI Responses API续传** (bandwidth-saving session resumption) | [#9117](https://github.com/agentscope-ai/QwenPaw/issues/9117) | 2 | **High** — solves real bandwidth problem for image-heavy workflows |
| **Skill catalog budget/diagnostics and on-demand loading** | [#9323](https://github.com/agentscope-ai/QwenPaw/issues/9323) | 1 | **High** — 89 skills → 22.6k catalog overhead per turn; measurable |
| **Welcome appearance settings page** (greeting/description overrides) | #8732 → [#9082](https://github.com/agentscope-ai/QwenPaw/pull/9082) | — | **In progress** |
| **Harness file isolation** into `.qwenpaw/` | [#9070](https://github.com/agentscope-ai/QwenPaw/issues/9070) | 3 | Medium — developer UX; straightforward implementation |
| **Plugin-based external memory system integration** | [#4439](https://github.com/agentscope-ai/QwenPaw/issues/4439) | 2 | Low-medium — architectural decision needed |

**Prediction**: The skill catalog budget system (#9323) and Responses API续传 (#9117) are likely near-term targets given their measurable performance impact. Memory archival (#8882) is a deeper architectural change that may appear in v2.4.x roadmap.

## 7. User Feedback Summary

**Pain Points:**
- **Desktop cold-start is painful**: Users report 11–25s hangs, WebView2 crashes, and degraded UI until backend fully initializes (multiple reports across #7363, #8115, #7841). The #8398 merge should address this; user testing needed.
- **Hub 2.3.0 upgrade breaks existing setups**: Multiple users hitting `runtime.docker.gpu` rejection, backend catalog 404s, and PawApp failures after runtime upgrade (#9316, #9318, #9319). This suggests insufficient backward-compatibility testing for the Hub provisioning layer.
- **CJK context accounting is broken**: A user lost 68 consecutive requests due to token undercounting for CJK text (#9295)—a systematic failure affecting all non-Latin language users.
- **MCP client fails silently on first connection**: One failed MCP connection permanently disables the client with no auto-retry (#9310), breaking multi-MCP workflows.

**Positive Signals:**
- QwenPaw harness is well-received overall (#9070 author says "I really enjoy using the QwenPaw harness")
- DeepSeek V4 Flash support added (#7794) with 1M-token window, addressing enterprise context needs
- Multi-agent collaboration skill triggers improved (#7795)—better skill discovery on first turn
- Community contributor first-timer (#9266) successfully resolved a plugin manifest mutation bug

**Use Cases Observed:**
- DevOps workflows with 12-model fallback chains across 4 providers
- Large-scale image iteration with multi-round corrections (bandwidth driver for #9117)
- SIP voice channel deployments (TTS, real-time speech)
- Enterprise Hub deployments with Docker provisioner and GPU passthrough
- Terraform CLI automation

## 8. Backlog Watch

Issues or PRs that are important but lack recent activity or maintainer attention:

| Item | Age | Issue/PR | concern | Recommendation |
|------|-----|----------|---------|----------------|
| Memory "forgetting" problem | 7 months | [#7571](https://github.com/agentscope-ai/QwenPaw/issues/7571) (referenced in #8882) | Users report agents lose important context; root cause is lack of TTL/decay in distilled memory | Needs triaged roadmap signal; #8882 is the architectural proposal |
| Full-backup is excessively slow | 7 months | [#4678](https://github.com/agentscope-ai/QwenPaw/issues/4678) (still open) | 800MB+ data takes several minutes; parallelization opportunity identified but never addressed | Should be tagged `help wanted` or assigned |
| External memory plugin integration | ~7 months | [#4439](https://github.com/agentscope-ai/QwenPaw/issues/4439) | Architectural question about third-party memory system hooks; unanswered | Needs a maintainer decision/response |
| CJK token undercount | New | [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) | Critical for non-English deployments; no fix PR yet; affects compact triggering globally | High priority; likely a one-line tokenizer config issue |
| MCP client no auto-retry | ~1 month | [#9310](https://github.com/agentscope-ai/QwenPaw/issues/9310) | Single failure permanently disables client; impacts multi-MCP setups | Needs owner assignment |
| Hub GPU config regression | 1 day | [#9318](https://github.com/agentscope-ai/QwenPaw/issues/9318) | Breaks existing GPU passthrough on 2.3.0 upgrade; no fix PR | Regression from recent release; needs hotfix |
| `pull_request_target` CI failures | ~11 days | [#9095](https://github.com/agentscope-ai/QwenPaw/issues/9095) | All PR workflows fail at startup with `startup_failure` and 0 jobs; branch protection cannot run | Affects all contributors; no fix PR visible |

**Note**: Issue #9095 (`pull_request_target` workflows failing) is particularly concerning for project health—it blocks all external contributions from running CI checks. If unaddressed, it will suppress community engagement. Issue [#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976) (mobile app) has been open 3 months without a roadmap response, which may affect user expectations.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>Let me analyze this GitHub data for ZeroClaw and create a structured project digest for 2026-12-17.

Let me organize the key information:

**Activity Overview:**
- 21 issues updated in last 24h (20 open, 1 closed)
- 50 PRs updated in last 24h (45 open, 5 merged/closed)
- 0 new releases

**Latest Releases:** None

**Top Issues by Activity:**
1. #8794 - Bug: stopping agent mid-work erases tool calls (created 2026-07-07, 10 comments)
2. #10780 - Enhancement: Restore proactive token-budget context compaction (created 2026-09-11, 6 comments)
3. #11553 - Enhancement: Merge split inbound messages (created 2026-10-06, 4 comments)
4. #13217 - Feature: OpenAI-compatible images endpoint (created 2026-12-10, 3 comments)
5. #13258 - Feature: Switch agent models live settings (created 2026-12-11, 2 comments)

**Closed Issues:**
- #11944 - Task: forget SOP run_revisions entries (closed, 2026-12-16)

**Top PRs:**
1. #13462 - feat(zerocode): add shared OIDC token refresh (created 2026-12-17, open)
2. #10407 - feat(sessions): add persistent session prompt attachments (open, large)
3. #13422 - refactor(runtime): decouple skills from agent (closed, 2026-12-17)
4. #13399 - fix(memory): prevent reindex from restoring cleared SQLite memories (open)
5. #13313 - feat(channels): add private webapp chat channel (open)


6. **High-Severity Bugs:**
- #13377 - S0 severity: Qdrant memory update deletes old note before writing new one (data loss risk)
- #13458 - S1 severity: Gemini top-level tool arguments silently discarded
- #8794 - S1 severity: stopping agent mid-work erases tool calls and thinking

I've identified critical data integrity and agent behavior issues that require immediate attention. The S0 bug in Qdrant memory update is particularly concerning, as it poses a direct data loss risk. The S1 severity bugs affecting agent tool interactions and argument handling could significantly impact system reliability and performance.
</think>


# ZeroClaw Project Digest — 2026-12-17

## 1. Today's Overview

ZeroClaw continues to show high development velocity with 50 PR updates and 21 issues processed in the past 24 hours. No new releases were published today. The project is actively advancing several large-scale features including a private webapp chat channel, a comprehensive Hindsight memory system with scheduled retention, and ongoing Goal framework improvements (currently at proposal 9/12). Security-related work is prominent, with OIDC token refresh handling and daemon-held refresh grants advancing. The memory subsystem shows the most active bugfix activity, with three concurrent fixes addressing data integrity issues in SQLite and Qdrant backends.

---

## 2. Releases

**None.** No new releases were published in the past 24 hours.

---

## 3. Project Progress

### Merged/Closed PRs (Today)

| PR | Title | Status |
|----|-------|--------|
| [#13422](https://github.com/zeroclaw-labs/zeroclaw/pull/13422) | refactor(runtime): decouple skills from agent and core tools | **Closed** |
| [#13123](https://github.com/zeroclaw-labs/zeroclaw/pull/13123) | feat(runtime): opt-in turn-end summary compaction | **Closed** |

**PR #13422** (merged 2026-12-17): Successfully relocated four skill tool implementations (`read_skill.rs`, `skill_http.rs`, `skill_manage.rs`, `skill_tool.rs`) under `crates/zeroclaw-runtime/src/skills/tools/`, maintaining backward-compatible public re-exports. This decoupling improves runtime modularity and reduces cross-crate dependencies.

**PR #13123** (merged 2026-12-17): Added opt-in turn-end summary compaction—once a turn's input reaches the `context_compression.threshold_ratio` of the context budget, the oldest whole turns are summarized rather than dropped, preserving conversational continuity.

### Significant Open PRs Advancing

| PR | Title | Size | Key Area |
|----|-------|------|----------|
| [#13462](https://github.com/zeroclaw-labs/zeroclaw/pull/13462) | feat(zerocode): add shared OIDC token refresh and resume handling | XL | Security/Auth |
| [#10407](https://github.com/zeroclaw-labs/zeroclaw/pull/10407) | feat(sessions): add persistent session prompt attachments | XL | Core/Sessions |
| [#13369](https://github.com/zeroclaw-labs/zeroclaw/pull/13369) | feat(memory): add Hindsight with standalone, scheduled retention | XL | Memory |
| [#13313](https://github.com/zeroclaw-labs/zeroclaw/pull/13313) | feat(channels): add private webapp chat channel (MVP) | XL | Channels |
| [#13330](https://github.com/zeroclaw-labs/zeroclaw/pull/13330) | feat(channels): add PWA capability to the web chat | XL | Channels |
| [#13399](https://github.com/zeroclaw-labs/zeroclaw/pull/13399) | fix(memory): prevent reindex from restoring cleared SQLite memories | M | Memory |
| [#13393](https://github.com/zeroclaw-labs/zeroclaw/pull/13393) | fix(memory): allow in-place SQLite updates at category/namespace limits | M | Memory |
| [#13121](https://github.com/zeroclaw-labs/zeroclaw/pull/13121) | feat(channels): fold message text into outbound media captions | L | Channels |

**PR #13462** (opened 2026-12-17): Introduces a single shared, refreshable bearer token source (`AuthTokenSource`) on `WssRoute` and `RpcClient`, consolidating initial connect, reconnect, direct re-probe, proactive refresh, and mid-session recovery into one canonical source. This is a critical security enhancement for OIDC device sessions.

**PRs #13313, #13330, #13316, #13315**: A coordinated series adding a private webapp chat channel with PWA installation support, configurable history retention (default 24h, 1h–7d bounds), and Markdown rendering for agent responses.

**PR #13369**: Implements the Hindsight memory backend with isolated agent/principal banks, recall, reflection, and standard memory tools, using a dedicated SQLite queue for scheduled extraction during configured hours.

---

## 4. Community Hot Topics

### Most Active Issues (by Comment Count)

| Issue | Title | Comments | Priority | Domain |
|-------|-------|----------|----------|--------|
| [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | [Bug]: stopping agent mid-work erases tool calls and thinking from context | 10 | P1 | Runtime |
| [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) | Restore proactive token-budget context compaction | 6 | P1 | Architecture |
| [#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553) | [Feature]: Merge split inbound messages reliably | 4 | P2 | Architecture |
| [#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217) | [Feature]: OpenAI-compatible images endpoint for `image_gen` | 3 | — | Tools |
| [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) | [Feature]: Switch agent models and update live settings on V4 | 2 | — | Config |

**Analysis:**

**#8794** (open since 2026-07-07) remains the highest-discussed issue, indicating persistent pain around the web dashboard's stop behavior. Users report that interrupting an agent mid-task causes its tool calls and reasoning to vanish from context entirely, making it appear the step never occurred. The underlying need is reliable task interruption with full state preservation—a core UX expectation for interactive AI agents.

**#10780** tracks the loss of proactive token-budget-driven context compaction following the removal of `context_compression` in v0.8.5. The community is pushing to restore this capability, which directly impacts long-running conversation quality and cost management. This is a high-stakes architectural regression affecting user experience at scale.

**#11553** addresses multi-message delivery fragmentation (notably from Signal), requiring per-channel debounce logic that preserves all attachments rather than just the first message's. This reflects real-world multi-platform deployment challenges.

---

## 5. Bugs & Stability

### Critical Bugs (S0–S1)

| Issue | Title | Severity | Age | Status |
|-------|-------|----------|-----|--------|
| [#13377](https://github.com/zeroclaw-labs/zeroclaw/issues/13377) | Qdrant memory update deletes old note before writing new one | **S0** | 3 days | Open |
| [#13458](https://github.com/zeroclaw-labs/zeroclaw/issues/13458) | Gemini top-level tool arguments silently discarded | **S1** | 1 day | Open |
| [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | Stopping agent mid-work erases tool calls and thinking | **S1** | 5+ months | Open |
| [#13259](https://github.com/zeroclaw-labs/zeroclaw/issues/13259) | `zeroclaw` shell tool uses `~/.zeroclaw` instead of agent's config dir | **S2** | 6 days | Open |

**#13377 — S0 Data Loss Risk:** The Qdrant backend performs a delete operation before a separate write, creating a race condition where a failed write permanently loses data. This is marked S0 (data loss / security risk) and requires immediate attention. **No fix PR exists yet.**

**#13458 — S1 Workflow Blocked:** When using the Gemini provider with prompt-based tool calling, tool arguments returned at the top level instead of nested under `arguments` are silently dropped, breaking tool execution entirely. **No fix PR exists yet.**

### Notable Bug Fixes In Progress

| PR | Title | Fixes |
|----|-------|-------|
| [#13399](https://github.com/zeroclaw-labs/zeroclaw/pull/13399) | fix(memory): prevent reindex from restoring cleared SQLite memories | [#13379](https://github.com/zeroclaw-labs/zeroclaw/issues/13379) |
| [#13393](https://github.com/zeroclaw-labs/zeroclaw/pull/13393) | fix(memory): allow in-place SQLite updates at category/namespace limits | [#13412](https://github.com/zeroclaw-labs/zeroclaw/issues/13412) |

**PR #13399** addresses a bug where `memory clear --yes` would report success, leave the database empty, but a subsequent `memory reindex` would restore the cleared rows from the old snapshot—defeating the user's explicit clear intent.

**PR #13393** fixes a quota enforcement issue where in-place updates to existing keys were incorrectly rejected once a category or namespace reached its entry limit.

### Other Active Bug Reports

| Issue | Title | Severity | Components |
|-------|-------|----------|------------|
| [#13412](https://github.com/zeroclaw-labs/zeroclaw/issues/13412) | Concurrent memory stores can exceed `max_entries_per_category` | S2 | Memory |
| [#13390](https://github.com/zeroclaw-labs/zeroclaw/issues/13390) | Markdown memory backend reads wrong `data_dir` | S2 | Memory |
| [#13389](https://github.com/zeroclaw-labs/zeroclaw/issues/13389) | UTF-16LE daily log breaks Markdown memory list | S2 | Memory |
| [#13379](https://github.com/zeroclaw-labs/zeroclaw/issues/13379) | `memory clear` empties SQLite but `memory reindex` restores entries | S2 | Memory |
| [#13259](https://github.com/zeroclaw-labs/zeroclaw/issues/13259) | Shell tool uses wrong config dir for `zeroclaw` commands | S2 | Tools |
| [#13154](https://github.com/zeroclaw-labs/zeroclaw/issues/13154) | Shell policy refuses quoted heredocs with special characters | S2 | Security/Sandbox |
| [#12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783) | PairingDialog caps at 6 digits while policy defaults to 32 | S2 | Web |
| [#13453](https://github.com/zeroclaw-labs/zeroclaw/issues/13453) | Retrying older release can downgrade Scoop bucket | S2 | CI |

---

## 6. Feature Requests & Roadmap Signals

### High-Priority Feature Requests

| Issue | Title | Priority | Signals |
|-------|-------|----------|---------|
| [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) | Restore proactive token-budget context compaction | P1 | Community demand, v0.8.5 regression |
| [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) | Switch agent models and update live settings on V4 | — | v0.9.2 target, schema V4 |
| [#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217) | OpenAI-compatible images endpoint for `image_gen` | — | Self-hosted image server support |
| [#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553) | Merge split inbound messages reliably | P2 | Signal channel fragmentation |
| [#13452](https://github.com/zeroclaw-labs/zeroclaw/issues/13452) | Add copy button to code blocks in dashboard chat | — | Dashboard UX improvement |

### Roadmap-Aligned PRs (In Review)

| PR | Title | Roadmap Phase |
|----|-------|---------------|
| [#11886](https://github.com/zeroclaw-labs/zeroclaw/pull/11886) | feat(goal): enforce tool pairing and foreground child fences | Goal V1 Proposal 9/12 |
| [#11885](https://github.com/zeroclaw-labs/zeroclaw/pull/11885) | feat(goal): fence live policy cutovers | Goal V1 Proposal 8/12 |
| [#13371](https://github.com/zeroclaw-labs/zeroclaw/pull/13371) | feat(goal): pause on ask_user and let ZeroCode users select answer | Goal V1 integration |
| [#13373](https://github.com/zeroclaw-labs/zeroclaw/pull/13373) | fix(goal): give worker turns ordinary session context | Goal V1 integration |
| [#13092](https://github.com/zeroclaw-labs/zeroclaw/pull/13092) | fix(goal): collect small post-publication fixes | Goal V1 cleanup |
| [#12995](https://github.com/zeroclaw-labs/zeroclaw/pull/12995) | feat(goal): edit objectives and start paused | Goal V1 objectives |

**Prediction for next version (v0.9.2):** Expect significant Goal framework completion (proposals 8-9/12 likely), live model switching capability, and potentially the new webapp chat channel MVP. Context compaction restoration may be bundled given its P1 status and active tracking.

---

## 7. User Feedback Summary

### Pain Points Identified from Issues

**Agent Interrupt Reliability (#8794):** Users express frustration that stopping an agent mid-task causes complete loss of work progress—tool calls and reasoning are erased rather than preserved. This undermines trust in the stop mechanism and creates a poor experience for interactive debugging or task management.

**Memory Backend Fragility:** Multiple reports (#13377, #13379, #13390, #13389, #13412) highlight that the memory subsystem has rough edges around atomicity, path resolution, encoding handling, and quota enforcement. Users relying on memory for persistent context report unexpected data loss or inconsistent behavior.

**Shell Tool Config Isolation (#13259):** When running ZeroClaw with a custom `--config-dir`, the `shell` tool's execution of `zeroclaw` commands does not respect this configuration, falling back to `~/.zeroclaw`. This breaks multi-tenant or sandboxed deployments.

**Dashboard Pairing UX (#12783):** The web dashboard's PairingDialog displays "6-digit code" placeholder and enforces `maxLength={6}` even though the default pairing policy issues 32-character alphanumeric codes, creating user confusion.

### Positive Signals

- Active PR #13313-#13330 series indicates strong community interest in self-hosted, private chat options with PWA support.
- PR #13123 (turn-end summary compaction) merged successfully, addressing a long-standing request for better long-conversation handling.
- The Goal framework continues to attract substantial contributions, suggesting community investment in the long-term architecture.

---

## 8. Backlog Watch

### Long-Standing Issues Requiring Maintainer Attention

| Issue | Title | Age | Comments | Gap |
|-------|-------|-----|----------|-----|
| [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | Stopping agent mid-work erases context | 5+ months | 10 | No clear path forward visible |
| [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) | Restore proactive token-budget context compaction | 3+ months | 6 | In-progress but no PR yet |
| [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) | Tracker: Daemon-held OIDC refresh grants (ADR-017) | 22 days | 1 | PR #13462 addresses this |

### Stalled PRs Needing Review

| PR | Title | Age | Status |
|----|-------|-----|--------|
| [#11886](https://github.com/zeroclaw-labs/zeroclaw/pull/11886) | feat(goal): enforce tool pairing and foreground child fences | ~2 months | Draft |
| [#11885](https://github.com/zeroclaw-labs/zeroclaw/pull/11885) | feat(goal): fence live policy cutovers | ~2 months | Draft |
| [#11889](https://github.com/zeroclaw-labs/zeroclaw/pull/11889) | docs(goal): document lifecycle and component ownership | ~2 months | Draft |
| [#11888](https://github.com/zeroclaw-labs/zeroclaw/pull/11888) | test(goal): cover cross-surface Goal conformance | ~2 months | Draft |

### Tasks Pending Confirmation

| Issue | Title | Purpose |
|-------|-------|---------|
| [#11830](https://github.com/zeroclaw-labs/zeroclaw/issues/11830) | drop the whole-file digest of Stable workflow | Architecture test cleanup |
| [#11829](https://github.com/zeroclaw-labs/zeroclaw/issues/11829) | confirm plugins run in notarized macOS desktop app | macOS desktop compatibility |
| [#11943](https://github.com/zeroclaw-labs/zeroclaw/issues/11943) | refuse Docker Publish dispatch to non-release tags | CI safety enforcement |

---

*Digest generated from ZeroClaw project data (zeroclaw-labs/zeroclaw) for 2026-12-17. All issue and PR links reference the project's GitHub repository.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*