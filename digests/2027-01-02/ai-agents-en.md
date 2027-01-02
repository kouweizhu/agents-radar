# OpenClaw Ecosystem Digest 2027-01-02

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2027-01-02 02:52 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

<think>The user wants me to generate a structured project digest for OpenClaw based on the provided GitHub data. Let me analyze the data and create a comprehensive digest following the specified sections.

Let me organize my analysis:

**Today's Overview:**
- Date: 2027-01-02
- Issues: 500 total (217 open/active, 283 closed) updated in last 24h
- PRs: 500 total (225 open, 275 merged/closed) updated in last 24h
- New releases: 3 (v2027.1.1-beta.1, v2026.12.27, v2026.12.26)

**Releases:**
1. v2027.1.1-beta.1 - paired device defaults change
2. v2026.12.27 - 101 commits, 95 PRs, 71 contributors
3. v2026.12.26 - 106 commits, 98 PRs, 73 contributors

**Project Progress:**
Looking at recent PRs (top ones by activity):
- Various fixes across iOS, Android, web-ui, gateway, etc.
- Security fixes like shared access check for restart messages
- Feature additions like LINE free reply token usage
- Performance improvements

**Community Hot Topics:**
Looking at issues by comment count:
1. #185111 - Large-session context reads (48 comments) - P1, bug
2. #181662 - npm update keeps Gateway stopped ~19 min (36 comments) - P2
3. #211588 - Plugin loads during agent runs recopy packages (29 comments) - P1
4. #137110 - Telegram sendDice support (17 comments) - P3, feature
5. #211784 - Cold transcript selection takes 5-130s (13 comments) - P2


6. #181791 - Durable owner-native execution provenance (13 comments) - P3, feature

Several critical performance issues are dominating the discussion. The large-session context reads problem (#185111) and plugin loading inefficiency (#211588) are both P1 severity and warrant immediate attention. The npm update Gateway stoppage (#181662) has generated significant community discussion at 36 comments. Platform-specific crashes are emerging, particularly on Windows and Android, suggesting compatibility gaps that need investigation.

Performance bottlenecks span multiple components: transcript selection latency (5-130s), HEIC processing failures, and database lock contention during cron operations. Session management problems include unbounded growth and completion wake failures. Notable PR activity includes an iOS message send fix (#238789), a plugin approval timeout fix (#206134), and a PostgreSQL upgrade compatibility check (#238840), among others addressing LINE platform integration, security improvements, and Android automation stability.

Critical issues requiring immediate attention include data loss during apply_patch operations, startup crashes on Linux AppImage and Windows Slack, state database write lock exhaustion from cron history maintenance, Telegram message queuing delays, and platform-specific crashes in Windows and Android environments. Key feature requests are emerging around Telegram dice support, durable execution provenance tracking, cron failure information exposure, audio transcription via LiteLLM, and autonomous goal recovery mechanisms.

The community is particularly focused on platform reliability issues, performance degradation in plugin loading and transcript processing, data loss prevention, and cross-platform compatibility. Long-standing gaps remain in security reviews, product decisions, and live reproduction environments for several critical issues, suggesting these areas need sustained attention to move forward effectively.
</think>


# OpenClaw Project Digest — 2027-01-02

---

## 1. Today's Overview

OpenClaw maintains high activity with 500 Issues and 500 PRs updated in the last 24 hours. The project released three versions in rapid succession (v2026.12.26, v2026.12.27, v2027.1.1-beta.1), indicating active development. Community engagement remains strong, though several critical P0/P1 bugs persist, including session state corruption risks and performance degradation in large sessions. Platform-specific issues (Windows startup stalls, Linux AppImage rendering, Android GPU crashes) suggest regression testing gaps. The maintainer team is actively processing PRs, with multiple security-sensitive and UX-friction fixes awaiting author response.

---

## 2. Releases

### v2027.1.1-beta.1
- **Key Change**: Paired device defaults now host chats by default on paired Macs and Linux machines. Users wanting command-only operation must set `nodeHost.workerRuns.enabled` to `false`. Applies to older pairings where this preference was not previously saved.
- **Reference**: [#236341](https://github.com/openclaw/openclaw/issues/236341) — Thanks @obviyus

### v2026.12.27
- **Stats**: 101 commits · 95 pull requests · 71 contributors
- **Details**: Release notes available at https://docs.openclaw.ai/releases/202

### v2026.12.26
- **Stats**: 106 commits · 98 pull requests · 73 contributors
- **Details**: Release notes available at https://docs.openclaw.ai/releases/202

---

## 3. Project Progress

### Notable Merged/Closed PRs (2027-01-02)

| PR | Description | Impact |
|----|-------------|--------|
| [#238789](https://github.com/openclaw/openclaw/pull/238789) | iOS: Add "Send again" button for failed messages | UX friction |
| [#238543](https://github.com/openclaw/openclaw/pull/238543) | CLI: Stop empty MCP server name from selecting every server | Security/UX |
| [#238840](https://github.com/openclaw/openclaw/pull/238840) | PostgreSQL: Verify tool scores survive upgrades | Data integrity |
| [#238717](https://github.com/openclaw/openclaw/pull/238717) | CLI: Show retained agent when templates add runs out of space | UX friction |
| [#238857](https://github.com/openclaw/openclaw/pull/238857) | UI: Fix iOS theme generation export check failure | CI/CD |
| [#238759](https://github.com/openclaw/openclaw/pull/238759) | Keep quota-resume note in history for prompt cache survival | Session state |

### Open PRs Under Review

| PR | Description | Status |
|----|-------------|--------|
| [#238614](https://github.com/openclaw/openclaw/pull/238614) | Keep private workspaces separate when sharing a sandbox | Security-sensitive, P1 |
| [#238812](https://github.com/openclaw/openclaw/pull/238812) | PostgreSQL: Route independent reads to separate reader endpoint | Compatibility, P2 |
| [#238306](https://github.com/openclaw/openclaw/pull/238306) | Keep saved chats private until current access is confirmed | Security, P1 |
| [#238816](https://github.com/openclaw/openclaw/pull/238816) | LINE: Use free reply token when message tool replies | Message delivery |
| [#238894](https://github.com/openclaw/openclaw/pull/238894) | Run slash commands sent alongside first message in channel | Session state |
| [#238895](https://github.com/openclaw/openclaw/pull/238895) | Use shared access check for restart messages | Security |

---

## 4. Community Hot Topics

### Most Active Issues (by comment count)

1. **[#185111](https://github.com/openclaw/openclaw/issues/185111)** — P1 Bug: Large-session context reads scan full transcript before applying model-context limits
   - 48 comments | Created 2026-10-26 | Last updated 2027-01-01
   - **Underlying need**: Performance optimization for retained sessions with 200k+ events; users experiencing 19-25 second snapshot reads

2. **[#181662](https://github.com/openclaw/openclaw/issues/181662)** — P2 Bug: npm update keeps Gateway stopped ~19 min during activating
   - 36 comments | Created 2026-10-23 | Last updated 2027-01-01
   - **Underlying need**: Faster update cycles; production downtime during upgrades

3. **[#211588](https://github.com/openclaw/openclaw/issues/211588)** — P1 Bug: Plugin loads recopy every package and dependency (2.5–11.7 s stalls)
   - 29 comments | Created 2026-12-03 | Last updated 2027-01-01
   - **Underlying need**: Plugin caching mechanism; agent run responsiveness

4. **[#137110](https://github.com/openclaw/openclaw/issues/137110)** — P3 Feature: Telegram sendDice support
   - 17 comments | Created 2026-09-03 | Last updated 2027-01-01
   - **Underlying need**: Native Telegram integration parity; interactive bot experiences

5. **[#211784](https://github.com/openclaw/openclaw/issues/211784)** — P2 Bug: Cold transcript selection takes 5-130s per pass (SQL only)
   - 13 comments | Created 2026-12-03 | Last updated 2027-01-02
   - **Underlying need**: Database query optimization; multi-agent setup stability

---

## 5. Bugs & Stability

### Critical (P0) — Active

| Issue | Title | Platform | Severity | Fix PR? |
|-------|-------|----------|----------|---------|
| [#164854](https://github.com/openclaw/openclaw/issues/164854) | Windows: prepared model runtime publication timed out | Windows | P0, UX release blocker | No |
| [#141443](https://github.com/openclaw/openclaw/issues/141443) | Linux AppImage 2026.8.2 shows blank/black window | Linux (Wayland) | Regression | No |
| [#238499](https://github.com/openclaw/openclaw/issues/238499) | GPU drivers crash when using OpenClaw UI with Ollama | Windows | Crash loop | No |
| [#117742](https://github.com/openclaw/openclaw/issues/117742) | Multi-file apply_patch leaves earlier deletions committed | All | Data loss | No |
| [#155152](https://github.com/openclaw/openclaw/issues/155152) | Windows: enabling Slack causes severe Gateway startup stalls | Windows | Regression | No |

### High Priority (P1) — Active

| Issue | Title | Impact | Fix PR? |
|-------|-------|--------|---------|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | Large-session context reads scan full transcript | UX friction | No |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Plugin loads recopy every package during agent runs | Performance stall | No |
| [#164427](https://github.com/openclaw/openclaw/issues/164427) | cron.history-maintenance holds state-DB writer lock 9.35s | Crash loop | No |
| [#155627](https://github.com/openclaw/openclaw/issues/155627) | Local Codex context-worker timeout aborts Telegram turns | UX friction | No |
| [#150918](https://github.com/openclaw/openclaw/issues/150918) | Telegram DM messages held in ingress during running turn | Message loss | No |
| [#167280](https://github.com/openclaw/openclaw/issues/167280) | Session controller Stop on Codex turn stalls next turn for minutes | Session state | No |

### Notable Regression Pattern
Multiple Windows-specific regressions reported (#164854, #155152, #238499) suggest regression testing coverage gaps for Windows environments.

---

## 6. Feature Requests & Roadmap Signals

### High-Engagement Feature Requests

| Issue | Title | Priority | Comments | Community Need |
|-------|-------|----------|----------|----------------|
| [#137110](https://github.com/openclaw/openclaw/issues/137110) | Telegram sendDice support | P3 | 17 | Native bot interactions |
| [#181791](https://github.com/openclaw/openclaw/issues/181791) | Durable owner-native execution provenance | P3 | 13 | Safe interruption recovery for Control Centre |
| [#211988](https://github.com/openclaw/openclaw/issues/211988) | LiteLLM plugin: transcribe inbound audio | P2 | 7 | Audio transcription via LiteLLM proxy |
| [#211568](https://github.com/openclaw/openclaw/issues/211568) | Durable Goal pursuit: recover autonomously | P2 | 7 | Autonomous recovery after run failures |
| [#209679](https://github.com/openclaw/openclaw/issues/209679) | Managed llama.cpp should use NVIDIA GPU on Linux | P2 | 7 | Local model performance (24x speed difference) |
| [#211030](https://github.com/openclaw/openclaw/issues/211030) | Codex runtime: cache ~30k-token start for subagents | P2 | 7 | Subagent startup performance |

### Potential Next Release Indicators
Based on active PRs and issue priorities:
- **Likely near-term**: PostgreSQL read/write separation (#238812), LINE reply token optimization (#238816), iOS UX polish (#238789, #238836, #238839)
- **Security pending**: Private workspace isolation (#238614), saved chats access confirmation (#238306)
- **Performance focus**: Session transcript optimization appears in multiple P1 issues

---

## 7. User Feedback Summary

### Persistent Pain Points

1. **Update Duration**: "npm update keeps Gateway stopped for ~19 minutes" (#181662) — Production deployment friction
2. **Plugin Performance**: "Plugin loads recopy every package and dependency" (#211588) — Developer experience degradation
3. **Session Unbounded Growth**: "Main session transcript grows unbounded" (#216716) — Long-running agent stability
4. **Message Delivery Uncertainty**: Multiple issues on failed message delivery (#185085, #238789) — Reliability concerns
5. **Windows Instability**: Three P0/P0-adjacent issues affecting Windows (#164854, #155152, #238499) — Platform reliability

### User Satisfaction Signals
- Community engagement remains high (500 issues/PRs activity in 24h)
- Contributors actively submitting PRs across platforms (iOS, Android, LINE, PostgreSQL)
- Issue reporters providing detailed reproduction steps and environment data

---

## 8. Backlog Watch

### Issues Needing Maintainer Attention (No Fix PR, Stale or Waiting)

| Issue | Title | Age | Status | Blocking |
|-------|-------|-----|--------|----------|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | Large-session context reads | ~68 days | ⏳ waiting on maintainer | P1 |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update Gateway downtime | ~71 days | ⏳ waiting on maintainer | P2 |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Plugin package recopy | ~30 days | ⏳ waiting on maintainer | P1 |
| [#137110](https://github.com/openclaw/openclaw/issues/137110) | Telegram sendDice | ~121 days | needs product decision | P3 |
| [#181791](https://github.com/openclaw/openclaw/issues/181791) | Durable execution provenance | ~71 days | needs product decision | P3 |
| [#164854](https://github.com/openclaw/openclaw/issues/164854) | Windows model runtime timeout | ~90 days | needs live repro | P0 |
| [#117742](https://github.com/openclaw/openclaw/issues/117742) | apply_patch data loss | ~153 days | needs security review | P0 |

### Security Items Pending Review

| Issue | Title | Priority | Review Needed |
|-------|-------|----------|---------------|
| [#117742](https://github.com/openclaw/openclaw/issues/117742) | apply_patch data corruption | P0 | Security review |
| [#181791](https://github.com/openclaw/openclaw/issues/181791) | Execution provenance | P3 | Security review |
| [#133987](https://github.com/openclaw/openclaw/issues/133987) | GitHub Copilot models unavailable | P2 | Security review |

### PRs Ready for Maintainer Review

| PR | Title | Size | Rating |
|----|-------|------|--------|
| [#206134](https://github.com/openclaw/openclaw/pull/206134) | Report plugin approval timeout correctly | S | 🦞 diamond lobster |
| [#205767](https://github.com/openclaw/openclaw/pull/205767) | Show which agent's session blocked update | S | 🦐 gold shrimp |
| [#162144](https://github.com/openclaw/openclaw/pull/162144) | Name startup phase overruns | S | 🦐 gold shrimp |
| [#226440](https://github.com/openclaw/openclaw/pull/226440) | Keep known no-fast-mode models after plugin reload | L | 🐚 platinum hermit |

---

*Generated: 2027-01-02 | Data source: openclaw/openclaw GitHub repository*

---

## Cross-Ecosystem Comparison

<think>The user wants a comprehensive cross-project comparison report based on the individual project digests I just created. Let me analyze the data across all four projects and synthesize a meaningful comparison.

Let me extract key metrics from each project:

**OpenClaw:**
- Issues: 500 total, 217 open, 283 closed - updated in 24h
- PRs: 500 total, 225 open, 275 merged/closed - updated in 24h
- Releases: 3 recent (v2027.1.1-beta.1, v2026.12.27, v2026.12.26)


- Activity: Extremely high (500 issues + 500 PRs = 1000 items in 24h)

**Hermes Agent:**
- Issues: 50 total, 39 open, 11 closed - updated in 24h
- PRs: 50 total, 45 open, 5 merged/closed - updated in 24h
- Releases: 1 stable (v1.1.3) + 2 canary builds
- Activity: Very high (100 items in 24h)

**IronClaw:**
- No activity in last 24h

**QwenPaw:**
- Issues: 5 total, all open
- PRs: 12 total, 11 open, 1 merged/closed
- Releases: None today
- Activity: Moderate (17 items in 24h)

**ZeroClaw:**
- Issues: 26 total, 20 open, 6 closed - updated in 24h
- PRs: 50 total, 45 open, 5 merged/closed - updated in 24h
- Releases: None today
- Activity: Very high (76 items in 24h)

Looking at the patterns across these projects, I'm noticing the ecosystem is quite uneven—OpenClaw dominates with massive activity while IronClaw is completely dormant. The PR-to-issue ratios vary significantly, with Hermes and ZeroClaw showing high collaboration activity, whereas QwenPaw has minimal PR engagement. Several common themes are emerging: session state and context management keep appearing across OpenClaw, Hermes, and QwenPaw; stability issues around cron scheduling, plugin loading, and UI components are affecting most projects; and security concerns around credentials, access controls, and prompt caching are becoming increasingly important to the community. Now I'm moving into the cross-project comparison report.
</think>


# Cross-Project Ecosystem Report — AI Agent & Personal AI Assistant Open-Source Landscape

**Date:** 2027-01-02 | **Scope:** OpenClaw · Hermes Agent · IronClaw · QwenPaw · ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant and agent open-source ecosystem is in a high-velocity expansion phase as of early 2027. **OpenClaw** dominates in raw volume—its 1,000 combined issue/PR updates in a single day outpaces the rest of the ecosystem combined, reflecting a large contributor base and possibly a broad, modular codebase touching many subsystems. **Hermes Agent** and **ZeroClaw** maintain strong secondary activity (~50–76 items/day), with Hermes demonstrating the most mature release cadence (v1.1.3 with 1,691 consolidated PRs) and ZeroClaw showing the most aggressive feature pipeline across multi-channel integrations (Telegram, WhatsApp, Mattermost, LINE). **QwenPaw** operates at a smaller scale (~17 items/day) but with purposeful, quality-focused PRs and active community engagement. **IronClaw** shows no recent activity, raising questions about its maintenance status. Across all active projects, three converging themes dominate: **session state integrity**, **cross-channel reliability**, and **security hardening**—indicating the ecosystem is collectively maturing past the "proof of concept" phase into production-grade stability work.

---

## 2. Activity Comparison

| Metric | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|--------|----------|--------------|----------|---------|----------|
| **Issues (24h)** | 500 | 50 | 0 | 5 | 26 |
| **PRs (24h)** | 500 | 50 | 0 | 12 | 50 |
| **Total Activity Items** | 1,000 | 100 | 0 | 17 | 76 |
| **Releases (today)** | 3 | 3 (1 stable + 2 canary) | 0 | 0 | 0 |
| **Merged/Closed PRs** | Not specified | 5 | 0 | 1 | 5 |
| **Open Issues** | 217 | 39 | 0 | 5 | 20 |
| **Open PRs** | 225 | 45 | 0 | 11 | 45 |
| **Security Advisories** | 0 flagged | 0 flagged | — | 0 flagged | 1 (RUSTSEC-2026-0752) |
| **P0–P1 Bugs Open** | 11+ | 5 | 0 | 3 | 7+ |
| **Community Contributors (recent)** | Very large | Large | Unknown | Active | Large |
| **Active Channels/Platforms** | iOS, Android, Web, Gateway | Desktop, CLI, Cloud | Unknown | Runtime, CLI, Console | Telegram, WhatsApp, Mattermost, LINE, Web |
| **Health Score (estimate)** | 🟢 High (high velocity + security focus) | 🟢 High (stable release + active review) | 🔴 Unknown (no activity) | 🟡 Medium (focused small team) | 🟢 High (high velocity + security fixes) |

**Interpretation:** OpenClaw is 10× larger in absolute volume than Hermes or ZeroClaw. QwenPaw's smaller footprint is not a weakness—it reflects focused, high-quality contributions from a tight community. IronClaw's inactivity is a red flag for ecosystem diversity.

---

## 3. OpenClaw's Position

### Advantages vs. Peers

| Dimension | OpenClaw | Peer Comparison |
|-----------|----------|-----------------|
| **Volume** | 1,000 items/24h — ecosystem leader | 10× the activity of Hermes/ZeroClaw |
| **Release cadence** | 3 releases in 72h (beta + two stable) | Faster than Hermes (monthly) or ZeroClaw |
| **Security posture** | Active security-sensitive PR review, MCP server hardening | ZeroClaw also active (13 findings addressed); Hermes (13-CVE audit) |
| **Multi-platform scope** | iOS, Android, Web UI, Gateway, CLI | ZeroClaw covers more channels; Hermes covers Desktop best |
| **Session management depth** | 11+ open P0–P1 session-state bugs | QwenPaw has 2 related bugs; Hermes resolved 2 today |
| **Community size** | "Very large" contributor base | Largest by an order of magnitude |

### Technical Approach Differences

| Aspect | OpenClaw | Hermes Agent | ZeroClaw |
|--------|----------|-------------|----------|
| **Architecture** | Modular (core + gateway + UI) | Monolithic Desktop + Cloud | Multi-channel gateway pattern |
| **Storage** | SQLite (state-DB, session transcripts) | Chat databases (~618 session files noted) | SQLite (per-session, daemon-managed) |
| **Context management** | Model-context limits, retain policies | Proactive compaction (planned restoration) | Token-budget compaction (removed, in-progress restore) |
| **Plugin system** | MCP + native plugins, approval protocol | Plugin approval with GUI pop-ups | Shell V1 approval policy tracker |
| **Update mechanism** | npm/Gateway (19-min downtime issue) | Standard app distribution | Standard app distribution |
| **Localization** | i18n expanding | i18n expanding (Bangla PR today) | French/Japanese/Spanish/Chinese catalogs |

### Community Size Comparison

OpenClaw's reported "very large" contributor base places it at ecosystem-scale, comparable to major open-source frameworks. Hermes Agent's ~100 items/day and ZeroClaw's ~76 items/day suggest mid-to-large communities. QwenPaw's ~17 items/day and tightly focused PRs indicate a smaller, expert-driven team. IronClaw's zero activity is a cautionary data point about maintenance sustainability in this ecosystem.

---

## 4. Shared Technical Focus Areas

The following requirements are emerging across multiple projects simultaneously, representing genuine ecosystem-level demands:

### Session State & Context Integrity
- **Affected:** OpenClaw (#185111, #164427, #167280), Hermes Agent (#144581, #51089, #121378), QwenPaw (#9602)
- **Need:** Reliable preservation of session state across restarts, compressions, and interruptions. Users run long multi-hour sessions with images, tool results, and summaries—state corruption is a blocking concern.
- **Note:** OpenClaw has the most severe manifestation (data loss in apply_patch); Hermes has resolved 2 session bugs today but carries 3 more.

### Scheduled Job Reliability
- **Affected:** OpenClaw (#181662, #13522), QwenPaw (#9600, #9605, #9607), ZeroClaw (#13522)
- **Need:** Cron job scheduling that respects user-specified limits, doesn't stall on failures, and doesn't cause recursion loops. Production operators are relying on scheduled tasks for automation.
- **Note:** QwenPaw has the clearest fix path (validation PRs merged/open); OpenClaw's Gateway downtime during updates is a broader deployment concern.

### Plugin/Extension Security & Performance
- **Affected:** OpenClaw (#211588, #238614, #238306), Hermes Agent (#9057, #9597), ZeroClaw (#13945)
- **Need:** Plugin approval workflows that prevent data leakage, cache mechanisms that avoid repeated package loading, and permission scoping that respects user intent.
- **Note:** OpenClaw's three open security-sensitive PRs represent the highest-stakes work in this category.

### Cross-Channel Message Delivery
- **Affected:** OpenClaw (#150918, #155627), Hermes Agent (#51282), ZeroClaw (#10976, #9718, #12597)
- **Need:** Messages must be delivered reliably across channels (Telegram, WhatsApp, LINE, Mattermost, ACP), with proper offset management, duplicate detection, and failure reporting. Channel parity is an ongoing challenge.
- **Note:** ZeroClaw has the most complex multi-channel footprint; OpenClaw's Telegram issues are the most severe.

### Multi-Agent & Subagent Orchestration
- **Affected:** OpenClaw (subagent context reuse), Hermes Agent (async delegation), ZeroClaw (Goal Mode), QwenPaw (#9527 — ephemeral teams)
- **Need:** Running multiple agents without context bleed, managing shared resources, and providing inter-agent communication primitives.
- **Note:** ZeroClaw's "Goal Mode V1" (slice 4/17) and QwenPaw's "ephemeral agent teams" represent the most forward-looking thinking here.

### Diagnostic & Developer Tooling
- **Affected:** OpenClaw (Gateway diagnostics), Hermes Agent (#48689 — false positives in `hermes doctor`), QwenPaw (#9597 — on-demand loading)
- **Need:** Operators need reliable self-service diagnostics that don't report stale vulnerabilities or false API key failures.

---

## 5. Differentiation Analysis

### Feature Focus

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|-----------|----------|--------------|---------|----------|
| **Primary focus** | Paired device ecosystem, cross-platform messaging | Desktop AI experience, session continuity | CLI-first agent runtime | Multi-channel social integration |
| **Distinctive feature** | Paired device defaults (mac/Linux host by default) | Rich Desktop UI with generative answer cards | Per-job reasoning control (`thinking_level`) | Live model switching (merged today) |
| **Context strategy** | Retain policies + model-context limits | Proactive compaction (restoring token-budget) | Per-session transcript | Token-budget compaction (removed, restoring) |
| **Channel integrations** | Telegram, LINE | Desktop-native, CLI | CLI/Runtime only | WhatsApp, Telegram, Mattermost, LINE, ACP, Web |
| **Platform coverage** | iOS, Android, Web UI, Gateway | macOS, Windows, Linux Desktop | Runtime (cross-platform) | Desktop (cross-platform) |
| **Distinctive architecture** | Gateway-as-hub with MCP protocol | SOP (Standard Operating Procedures) crate extraction | Tool-centric runtime | Multi-channel daemon with bounded file updates |

### Target Users

| Project | Primary User | Secondary |
|---------|-------------|-----------|
| **OpenClaw** | Power users with paired device ecosystems; developers running agents across desktop and mobile | Enterprise teams needing multi-device coordination |
| **Hermes Agent** | Desktop-first users wanting seamless AI interaction; Cloud subscribers | Developers integrating via MCP |
| **QwenPaw** | CLI power users and automation engineers | Developers building cron-driven agent workflows |
| **ZeroClaw** | Social media community managers; multi-channel operators | Developers wanting cross-platform messaging agents |

### Technical Architecture Differences

| Aspect | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|--------|----------|--------------|---------|----------|
| **Design philosophy** | Device pairing + messaging hub | Integrated Desktop experience | Modular runtime + CLI | Multi-channel gateway |
| **State persistence** | Per-session SQLite + retain policies | Chat databases + per-session transcripts | Per-session SQLite (~618 noted) | Per-session SQLite + daemon management |
| **Plugin model** | MCP + native plugins with approval protocol | MCP with GUI approval pop-ups | Tool registration + MCP (planned) | Shell V1 approval policy |
| **Update mechanism** | npm/Gateway with ~19-min downtime | Standard app distribution | Runtime self-update | App distribution |
| **Security approach** | Shared access checks, sandbox preservation | Sandbox preservation (13 findings addressed) | JSON pointer validation, RPC safeguards | RUSTSEC-aware (1 advisory flagged today) |

---

## 6. Community Momentum & Maturity

### Activity Tiers

| Tier | Project | Characteristics |
|------|---------|----------------|
| **Tier 1 — Ecosystem Leader** | **OpenClaw** | 1,000 items/day; dozens of simultaneous features; security-sensitive PRs; 500-issue open backlog; rapid release cadence |
| **Tier 2 — Rapid Iteration** | **Hermes Agent**, **ZeroClaw** | 50–100 items/day; stable release cadence; large contributor base; security audits in progress; major features in stacked PRs |
| **Tier 3 — Focused Development** | **QwenPaw** | ~17 items/day; small expert team; high PR quality; quick bug turnaround; 5 open issues all actively triaged |
| **Tier 4 — At Risk / Dormant** | **IronClaw** | No activity; maintenance status unknown; ecosystem risk |

### Which Projects Are Rapidly Iterating vs. Stabilizing

| Project | Phase | Evidence |
|---------|-------|----------|
| **OpenClaw** | 🚀 Rapid iteration | 3 releases in 72h; 11+ P0–P1 bugs open; massive PR volume; new features shipping weekly |
| **ZeroClaw** | 🚀 Rapid iteration | Goal Mode (4/17 slices), SOP extraction, live model switching, 45 open PRs |
| **Hermes Agent** | 🔄 Transitioning toward stabilization | v1.1.3 stable release; 1,691 PRs consolidated; active security audit; fewer P0–P1 bugs |
| **QwenPaw** | 🎯 Focused iteration | Small, quality-first; cron fixes in rapid succession; per-job reasoning feature maturing |
| **IronClaw** | ⚠️ Unknown | No recent activity; maintenance status unconfirmed |

---

## 7. Trend Signals

Based on community feedback across all active projects, the following signals are worth tracking for AI agent developers and decision-makers:

### 1. Session Continuity Is the #1 Production Requirement
Every project has open session-state bugs. Users are running multi-hour, multi-turn agentic workflows where context loss is not acceptable. **Context management is the new reliability benchmark.** Projects that ship robust compaction, snapshot persistence, and restart recovery will have a significant competitive advantage.

### 2. Security Is No Longer Optional — It's Table Stakes
OpenClaw, Hermes Agent, and ZeroClaw all have active security-sensitive PRs in review. OpenClaw carries the highest-risk bugs (data loss in apply_patch; shared access check bypass). Hermes has completed a 13-finding security audit. ZeroClaw has an active RUSTSEC advisory. **Developers integrating these frameworks should assume security review is required before production deployment.**

### 3. Multi-Channel Is Table Stakes; Reliability Is the Differentiator
ZeroClaw's multi-channel integration (Telegram, WhatsApp, Mattermost, LINE) is becoming the norm expectation. However, message delivery failures, duplicate messages, and broken mentions indicate that **cross-channel reliability is still an unsolved problem** across the ecosystem. Operators need delivery confirmation, not just ingress acknowledgment.

### 4. Subagent and Multi-Agent Orchestration Is Emerging as a Major Theme
OpenClaw (subagent context reuse), ZeroClaw (Goal Mode), Hermes Agent (async delegation), and QwenPaw (ephemeral teams) are all independently arriving at multi-agent orchestration patterns. This convergence suggests **agent-to-agent communication and shared-context management will be the next major feature battleground** in 2027.

### 5. The CLI-to-Desktop Gradient Is Real
QwenPaw targets CLI-first power users; Hermes Agent targets Desktop-first consumers. OpenClaw and ZeroClaw cover both. This gradient suggests the ecosystem is **splitting between developer-centric and end-user-centric agent experiences**, each with distinct UX, deployment, and integration requirements.

### 6. Plugin Systems Are Maturing But Still Risky
Plugin loading stalls (OpenClaw), stale tool handle warnings (Hermes), and MCP permission issues (ZeroClaw) indicate plugin ecosystems are growing faster than security and performance safeguards. **Plugin caching, sandboxing, and approval UX are common unmet needs** across all projects.

### 7. Update Mechanisms Need Rethinking
OpenClaw's 19-minute Gateway downtime during npm updates is a production deployment risk that affects enterprise operators. This pattern—where the update mechanism is slower and more disruptive than the application itself—may push operators toward containerized deployments or Hermes-style app distribution models.

---

*Cross-project analysis synthesized from GitHub activity data for OpenClaw, Hermes Agent, IronClaw, QwenPaw, and ZeroClaw on 2027-01-02. All metrics reflect last-24-hour activity unless otherwise noted.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to generate a structured project digest for the Hermes Agent project based on the provided GitHub data. Let me analyze the data and create a comprehensive digest following the specified sections.

Key data points:
- Issues updated in last 24h: 50 (open/active: 39, closed: 11)
- PRs updated in last 24h: 50 (open: 45, merged/closed: 5)
- New releases: 3 (v1.1.3, canary.20270101T192859Z-v1.1.3, canary.20270101T064715Z-v1.1.2)

Latest Releases:
- v1.1.3: Patch release, 1,691 PRs merged since v1.1.2, released Jan 1, 2027
- Two canary builds also released

Latest Issues (showing top by comment count):
1. #48689 - Bug: hermes doctor reports stale npm vulnerability and false-positive gemini (7 comments)
2. #144581 - Bug: in-place compaction mid-turn stores image turn's agent-only text (7 comments) - CLOSED
3. #175511 - Bug: Compaction takes summary that a tool result only quotes (6 comments)
4. #181529 - Feature: First-party generative UI (rich answer cards) in Desktop (5 comments)
5. #51184 - Bug: Cron job reports false-positive delivery when LINE adapter broken (4 comments)
6. #51318 - Feature: RTL/Bidi text direction detection (3 comments)
7. #72287 - Bug: Live subagent activity panel empty under hermes serve (3 comments)
8. #51250 - Feature: GUI pop-up for memory approval (3 comments)
9. #156226 - Bug: hermes skills audit prints verdicts but never persists them (3 comments)


10. #167667 - Bug: Prompt-cache keep-alive replay sends shorter effective prompts (3 comments)

I've identified several critical issues with prompt caching and memory handling that need attention. The top bugs include a stale vulnerability report in hermes doctor, a compaction issue where image turn text gets incorrectly stored, and a problematic caching mechanism that shortens prompt keep-alive messages. These are particularly concerning for system reliability and data integrity.

The PR activity reveals ongoing development across multiple components. Desktop SSH handling, cron job safety filters, and gateway event management are receiving targeted improvements. Notably, the team is enhancing local agent capabilities for Linux and implementing a robust persistence rollback mechanism to handle corrupt payloads and lineage data.

Key focus areas include performance optimization, security hardening, and cross-platform compatibility, with specific attention to vision tool enhancements and MCP integration challenges.

The next wave of pull requests addresses critical infrastructure improvements: session state management, platform-specific fixes for Telegram and Discord, tool invalidation strategies, and async delegation state handling. Additionally, multilingual support is expanding through Bangla translation documentation.

The emerging feature requests highlight user interface refinement, particularly around rich answer card generation, RTL/Bidi text directionality, and more intuitive memory approval mechanisms. These improvements aim to enhance user experience and accessibility across different linguistic and interaction contexts.

Security and stability concerns are prominent, with multiple critical bugs requiring immediate attention. Notably, several high-priority issues involve session state management, tool execution reliability, and provider compatibility, indicating a need for robust error handling and cross-platform validation.

The project demonstrates active development, maintaining a substantial backlog of feature requests and bug fixes across various components. Continuous refinement of platform integrations, tool management, and user interface design remains a key focus for the Hermes Agent development team.
</think>


# Hermes Agent Project Digest

## January 2, 2027

---

## 1. Today's Overview

Hermes Agent enters 2027 with strong development momentum, having released **v1.1.3** on January 1st—a patch release consolidating 1,691 PRs since v1.1.2 across all distribution channels. The past 24 hours saw substantial activity with 50 issues and 50 PRs updated, indicating active maintenance and feature development. The project shows healthy engagement with 5 PRs merged/closed and 11 issues resolved, while 39 issues and 45 PRs remain active. The mix of bug fixes (many marked P1-P2 severity), performance improvements, and feature additions reflects a mature project balancing stability with continued evolution.

---

## 2. Releases

### v1.1.3 (Released January 1, 2027)
**Release URL:** [NousResearch/hermes-agent Releases](https://github.com/NousResearch/hermes-agent/releases)

**Key Details:**
- **Type:** Patch release
- **Scope:** 1,691 PRs merged since v1.1.2
- **Distribution Channels Updated:**
  - Desktop apps (macOS .dmg/.zip, Windows installers, Linux AppImages)
  - Microsoft Store app
  - CLI
  - Docker images
  - Hermes Cloud

**No breaking changes or migration notes specified** in this release.

### Canary Builds
Two canary builds were also published today:
- `canary.20270101T192859Z-v1.1.3`
- `canary.20270101T064715Z-v1.1.2`

---

## 3. Project Progress

### Merged/Closed PRs (5 total)
| PR | Description | Component |
|----|-------------|-----------|
| [#121378](https://github.com/NousResearch/hermes-agent/pull/121378) | In-place compaction does not end plugin context engine's session | Compression |
| [#51089](https://github.com/NousResearch/hermes-agent/issues/51089) | Session resume losing in-progress tool-loop or compression state | Sessions |
| [#51282](https://github.com/NousResearch/hermes-agent/issues/51282) | Discord DM voice messages TTS auto-reply fix | Gateway/Voice |
| [#51046](https://github.com/NousResearch/hermes-agent/issues/51046) | i18n support for Telegram BotCommand menu descriptions | Messaging |
| [#171521](https://github.com/NousResearch/hermes-agent/issues/171521) | Status bar hardware item shows only first GPU on multi-GPU host | CLI |

### Active PRs Advancing (Top Items)
| PR | Description | Impact |
|----|-------------|--------|
| [#181818](https://github.com/NousResearch/hermes-agent/pull/181818) | **Desktop SSH cleanup fix** - Stops leaving orphaned SSH processes and prevents rapid reconnection loops | Critical Desktop |
| [#175684](https://github.com/NousResearch/hermes-agent/pull/175684) | **Persistence rollback on corrupt payloads** - Fails gracefully with `AuthorityRefusal` on malformed data | Security/Stability |
| [#173532](https://github.com/NousResearch/hermes-agent/pull/173532) | **Sandbox preservation on update restart** - Fixes 13 security findings from desktop-electron audit | Security |
| [#181831](https://github.com/NousResearch/hermes-agent/pull/181831) | **Cron report truncation handling** - Keeps safety-filter truncated reports as incomplete | Reliability |
| [#176833](https://github.com/NousResearch/hermes-agent/pull/176833) | **Performance: lazy sandbox streams** - 12.3x faster cold marker probe | Performance |
| [#181724](https://github.com/NousResearch/hermes-agent/pull/181724) | **Add/remove local agent in Hermes Light on Linux** | Desktop/Linux |
| [#153378](https://github.com/NousResearch/hermes-agent/pull/153378) | **MCP `${latest:<glob>}` resolution** - Version-agnostic server paths | Tools/MCP |

---

## 4. Community Hot Topics

### Most Active Issues by Engagement

| # | Issue | Comments | Theme |
|---|-------|----------|-------|
| [#48689](https://github.com/NousResearch/hermes-agent/issues/48689) | `hermes doctor` reports stale npm vulnerability and false-positive gemini invalid API key | 7 | Diagnostic reliability |
| [#144581](https://github.com/NousResearch/hermes-agent/issues/144581) | In-place compaction corrupts image turn user rows after reload | 7 | Session data integrity |
| [#175511](https://github.com/NousResearch/hermes-agent/issues/175511) | Compaction summary quoting causes tool results to be dropped | 6 | Context compression logic |
| [#181529](https://github.com/NousResearch/hermes-agent/issues/181529) | First-party generative UI (rich answer cards) in Desktop | 5 | UI enhancement |
| [#51079](https://github.com/NousResearch/hermes-agent/issues/51079) | CLI command to send messages to running session via IPC | 2 👍 | Developer tooling |

### Underlying Needs Analysis

**1. Session Integrity (Issues #48689, #144581, #175511)**
The cluster of compaction and session-related bugs indicates users rely heavily on long-running conversations with complex contexts (images, tool results, summaries). Users need confidence that session state persists correctly across restarts and compressions.

**2. Rich Desktop UI (Issue #181529)**
User request for ChatGPT-style interactive answer cards reflects demand for improved information density and readability. This is a significant UX differentiator request.

**3. Cross-Platform IPC (Issue #51079)**
Developer power users want to integrate Hermes with external scripts and tools, suggesting use as an automation hub rather than just a chatbot.

---

## 5. Bugs & Stability

### Critical/High Severity Bugs (P1-P2)

| Priority | Issue | Component | Status | Fix PR |
|----------|-------|-----------|--------|--------|
| **P2** | [#48689](https://github.com/NousResearch/hermes-agent/issues/48689) | CLI/Auth | Open | — |
| **P2** | [#144581](https://github.com/NousResearch/hermes-agent/issues/144581) | Sessions/Compression | **Closed** | [#121378](https://github.com/NousResearch/hermes-agent/pull/121378) |
| **P2** | [#167667](https://github.com/NousResearch/hermes-agent/issues/167667) | Providers/Billing | Open | — |
| **P2** | [#51184](https://github.com/NousResearch/hermes-agent/issues/51184) | Gateway/Cron | Open | — |
| **P2** | [#51132](https://github.com/NousResearch/hermes-agent/issues/51132) | Tools/Windows | Open | — |

### Notable Bug Reports

**New Today:**
- [#181857](https://github.com/NousResearch/hermes-agent/issues/181857) **Desktop Voice Chat echo barge-in** — Chained voice mode cuts replies when mic hears speakers; workaround is lowering mic gain. Confirms acoustic feedback detection is needed.

**High Impact Open Issues:**
- [#167667](https://github.com/NousResearch/hermes-agent/issues/167667) **Prompt-cache keep-alive replay sends shorter prompts** — Causes repeated cache writes with Claude via OpenRouter, potentially increasing costs and latency.
- [#51184](https://github.com/NousResearch/hermes-agent/issues/51184) **LINE adapter false-positive delivery** — Cron jobs report success when messages cannot be sent.
- [#51132](https://github.com/NousResearch/hermes-agent/issues/51132) **Windows computer_use refuses to launch apps** — Agent incorrectly claims it "can't directly launch apps."

### Stability Concerns
- Multiple session-state risks flagged (`sweeper:risk-session-state`) across issues and PRs
- Several message delivery risks identified (`sweeper:risk-message-delivery`)
- Mixed-scope issues indicate growing system complexity

---

## 6. Feature Requests & Roadmap Signals

### High-Interest Feature Requests

| # | Request | Votes | Component | Likelihood |
|---|---------|-------|-----------|------------|
| [#181529](https://github.com/NousResearch/hermes-agent/issues/181529) | Generative UI / rich answer cards | 5 comments | Desktop | High |
| [#51318](https://github.com/NousResearch/hermes-agent/issues/51318) | RTL/Bidi majority-based detection + manual toggle | 3 comments | Desktop | Medium |
| [#51250](https://github.com/NousResearch/hermes-agent/issues/51250) | GUI pop-up for memory approval | 3 comments, 1 👍 | Desktop | Medium |
| [#57664](https://github.com/NousResearch/hermes-agent/issues/57664) | Per-topic model override for Gateway | 3 comments, 1 👍 | Gateway | Medium |
| [#78786](https://github.com/NousResearch/hermes-agent/issues/78786) | Telegram business account management | 2 comments | Telegram | Medium |
| [#181659](https://github.com/NousResearch/hermes-agent/pull/181659) | OpenRouter strict: false for optional tool inputs | 1 comment | OpenRouter | Merging |
| [#180375](https://github.com/NousResearch/hermes-agent/issues/180375) | One window for all gateways with autopilot | 1 comment | Desktop | Low-Medium |

### Predicted Next Version Priorities

Based on PR activity and issue engagement, likely near-term work includes:
1. **Desktop polish** — SSH cleanup, chat database recovery guidance, safety filter UX
2. **MCP improvements** — Version-agnostic server resolution is PR-active
3. **Session reliability** — Persistence rollback and compression fixes indicate ongoing session stability work
4. **Cross-platform parity** — Telegram/Discord delivery fixes and approval protocol work

---

## 7. User Feedback Summary

### Pain Points

| Pain Point | Frequency | Evidence |
|------------|-----------|----------|
| **Session state loss on restart/interruption** | High | Issues #51089 (closed), #144581 (closed), #88362 |
| **Diagnostic tools give false positives** | Medium | Issue #48689 (stale vulnerability, bad API key check) |
| **Voice echo in Desktop** | New/Active | Issue #181857 |
| **Multi-GPU visibility limited** | Medium | Issue #171521 (closed but issue persists) |
| **Windows app launching broken** | Medium | Issue #51132 |

### Use Cases Revealed

1. **Multi-gateway management** — Users run multiple Hermes instances and need better window/session switching (#180375)
2. **Fleet management** — Enterprise users want agent readiness checks across profiles (#51338)
3. **Plugin-heavy workflows** — Memory approval UX needs GUI parity with tool approvals (#51250)
4. **RTL language support** — Arabic-speaking users affected by text direction heuristics (#51318)

### Satisfaction Signals
- Active development across all platforms (macOS, Windows, Linux, Desktop)
- i18n expansion (new Bangla translation PR #51306)
- Security audit findings being actively addressed (#173532)

---

## 8. Backlog Watch

### Long-Unanswered Important Issues Needing Maintainer Attention

| # | Issue | Age | Priority | Gap |
|---|-------|-----|----------|-----|
| [#51338](https://github.com/NousResearch/hermes-agent/issues/51338) | Fleet-wide agent readiness checks | 6+ months | P3 | Needs decision on scope |
| [#51291](https://github.com/NousResearch/hermes-agent/issues/51291) | Cross-platform typed approval protocol | 6+ months | P3 | Needs design decision |
| [#51318](https://github.com/NousResearch/hermes-agent/issues/51318) | RTL/Bidi text direction detection | 6+ months | P3 | Needs decision |
| [#57664](https://github.com/NousResearch/hermes-agent/issues/57664) | Per-topic model override | 6+ months | P3 | Needs decision |
| [#51317](https://github.com/NousResearch/hermes-agent/pull/51317) | Invalidate cached terminal environments | 6+ months | P2 | Needs review |
| [#60031](https://github.com/NousResearch/hermes-agent/pull/60031) | Stream exponential backoff | 6+ months | P2 | Needs review |

### Stale PRs Requiring Action

| # | PR | Age | Description | Blocking |
|---|-----|-----|-------------|----------|
| [#60031](https://github.com/NousResearch/hermes-agent/pull/60031) | Stream retry/backoff fixes | 6 months | P2, priority-4 | Streaming stability |
| [#51310](https://github.com/NousResearch/hermes-agent/pull/51310) | Async-delegation state writers | 6 months | P3, priority-1 | Delegation dashboard |
| [#156495](https://github.com/NousResearch/hermes-agent/pull/156495) | MCP app-only tools exclusion | 2+ months | P3, security | Tool schema correctness |
| [#51317](https://github.com/NousResearch/hermes-agent/pull/51317) | Terminal environment cache invalidation | 6 months | P2 | Runtime consistency |

---

## Summary Metrics

| Metric | Value |
|--------|-------|
| Issues Active | 39 |
| Issues Closed (24h) | 11 |
| PRs Open | 45 |
| PRs Merged/Closed | 5 |
| New Releases | 1 (v1.1.3) + 2 canaries |
| Critical Bugs (P1-P2) | 8 open |
| Feature Requests (P3) | 12+ active |

---

*Digest generated for 2027-01-02. Data sourced from NousResearch/hermes-agent GitHub activity.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>Let me analyze the GitHub data for QwenPaw and create a structured digest for 2027-01-02.

Key observations from the data:
1. No new releases today
2. 5 issues, all open/active
3. 12 PRs, 11 open, 1 closed/merged
4. Activity seems focused on bug fixes, especially around cron scheduling, UI issues, and session/transcript handling

Let me organize this into the requested sections.

Looking at the issues:
- #9527: Feature request for task-driven ephemeral agent teams (complex feature)
- #9604: UI bug with input focus loss in question_modal
- #9600: Cron bug where repeat-count is silently dropped
- #9602: Bug with recall_history not working across sessions
- #9598: UI auto-refresh issue

Looking at PRs:
- #9607: Fix for cron repeat validation (open)
- #9603: Shell command output fix (open)
- #9605: Another cron fix (closed)
- #9606: Fix for the question_modal bug (#9604)
- #9601: JSON pointer validation fix
- #9557: Console performance fix
- #8770: Runtime startup fix
- #8476: Per-job reasoning control feature
- #9230: Port binding fix
- #9229: MCP tool permissions fix
- #9057: Stale tool handles warning
- #9597: On-demand loading for run_tool_batch

The most active topics seem to be:
1. Cron scheduling bugs (multiple PRs addressing the same issue)
2. UI stability issues (focus loss, auto-refresh)
3. Session/transcript handling
4. Shell tool improvements

Let me write this up in a structured format.
</think>


# QwenPaw Project Digest — 2027-01-02

---

## 1. Today's Overview

QwenPaw shows high development activity on January 2nd with **12 PRs updated** and **5 issues active** in the last 24 hours. The project is primarily focused on bug fixing and stability improvements, particularly around cron job scheduling, UI component stability, and session management. No new releases were published today. Community contributors are actively addressing several interrelated bugs—particularly around the cron update functionality where `--repeat-count` was being silently discarded—suggesting a coordinated effort to improve reliability before the next release. The absence of merged PRs today (1 closed, likely merged) indicates code review is in progress rather than finalization.

---

## 2. Releases

**No new releases** were published today. The latest release remains **v2.3.1.post1** (2026-12-25).

---

## 3. Project Progress

### Merged/Closed PRs (1 item)
| PR | Author | Description |
|----|--------|-------------|
| [#9605](https://github.com/agentscope-ai/QwenPaw/pull/9605) | 2002yang | fix(cli): reject repeat limits cron update would silently drop — Addresses the cron `--repeat-count` validation bug by requiring `--repeat-end-type count` when specifying a count |

### Open PRs Under Review (11 items)
| PR | Author | Size | Description |
|----|--------|------|-------------|
| [#9607](https://github.com/agentscope-ai/QwenPaw/pull/9607) | yy666261 | M | fix(cli): validate repeat limits during cron updates — Validates merged schedule before PUT request, preserves valid partial updates |
| [#9606](https://github.com/agentscope-ai/QwenPaw/pull/9606) | M47E1 | L | fix(console): stabilize custom tool renderer component references — Fixes #9604 input focus loss |
| [#9603](https://github.com/agentscope-ai/QwenPaw/pull/9603) | kozure | L | fix(shell): bounded, ordered, exit-coded command output — Addresses 1 MiB capture limit truncation |
| [#9601](https://github.com/agentscope-ai/QwenPaw/pull/9601) | lcq225 | M | fix(creator/json_pointer): reject non-RFC 6901 array indices |
| [#9597](https://github.com/agentscope-ai/QwenPaw/pull/9597) | kaiyue-ai | M | perf(tools): load run_tool_batch syntax and examples on demand |
| [#9557](https://github.com/agentscope-ai/QwenPaw/pull/9557) | shadowabi | M | perf(console): cache session timestamp formatter and memoize the switch menu |
| [#8770](https://github.com/agentscope-ai/QwenPaw/pull/8770) | jerry1993-tech | XL | fix(runtime): reject chats until background startup completes |
| [#8476](https://github.com/agentscope-ai/QwenPaw/pull/8476) | jerry1993-tech | L | feat(jobs): add thinking_level to JobRuntimeSpec for per-job reasoning control |
| [#9230](https://github.com/agentscope-ai/QwenPaw/pull/9230) | Jiayze | S | fix(cli): publish the bound port before standalone app startup |
| [#9229](https://github.com/agentscope-ai/QwenPaw/pull/9229) | Jiayze | M | fix(console): keep MCP tool permissions open while saving |
| [#9057](https://github.com/agentscope-ai/QwenPaw/pull/9057) | Jiayze | M | fix(plugins): warn when stale tool handles are rejected |

**Key Themes:**
- **Cron reliability**: Two PRs (#9605 merged, #9607 open) address silent data loss in scheduled job updates
- **UI stability**: Focus fixes (#9606) and performance optimizations (#9557, #9597)
- **Shell tool robustness**: Bounded output handling (#9603)
- **Runtime initialization**: Preventing hangs during startup (#8770)

---

## 4. Community Hot Topics

### Most Active Issues (by comments)

| Issue | Author | Comments | Summary |
|-------|--------|----------|---------|
| [#9527](https://github.com/agentscope-ai/QwenPaw/issues/9527) | djj532 | 3 | **[Feature] Support Task- and Phase-Driven Ephemeral Agent Teams** — Proposes replacing static org-chart role definitions with dynamic, task-driven team assembly. Highest comment count suggests strong community interest in architectural evolution. |
| [#9604](https://github.com/agentscope-ai/QwenPaw/issues/9604) | One-sixth | 2 | **[Bug] QwenPaw宿主前端 bug：question_modal 输入时编辑框随机失焦** — Chinese user reports 5–15 second random focus loss in text input; root cause identified in re-rendering of `console/assets/index-D9pgOvV5.js`. Fix PR #9606 already open. |
| [#9600](https://github.com/agentscope-ai/QwenPaw/issues/9600) | yy666261 | 2 | **[Bug] cron update silently drops --repeat-count** — Confirmed bug affecting `main` and `v2.3.1.post1`; silently converts finite schedules to unbounded ones. Related PRs #9605 (merged) and #9607 (open). |
| [#9602](https://github.com/agentscope-ai/QwenPaw/issues/9602) | yAass2468 | 1 | **[Bug] per-session transcript 后 recall_history 无法跨会话检索** — Session isolation bug: `recall_history` only searches current session instead of all sessions as documented. Contradicts stated behavior. |
| [#9598](https://github.com/agentscope-ai/QwenPaw/issues/9598) | josec403 | 1 | **[Feature] Console web UI randomly auto-refreshes** — Irregular auto-refresh during message sending/streaming in clean setup. |

**Underlying Needs Analysis:**
- **Architectural flexibility**: Issue #9527 signals demand for more dynamic agent orchestration beyond fixed role hierarchies
- **Reliability in scheduling**: Cron bugs indicate enterprise users relying on scheduled jobs need stronger validation
- **UI predictability**: Multiple UI bugs suggest the web console needs more rigorous stability testing

---

## 5. Bugs & Stability

### Critical Issues (High Priority)

| Issue/PR | Type | Description | Status |
|----------|------|-------------|--------|
| [#9600](https://github.com/agentscope-ai/QwenPaw/issues/9600) / [#9605](https://github.com/agentscope-ai/QwenPaw/pull/9605) | Critical | Cron `--repeat-count` silently dropped → infinite loops in scheduled jobs | Fix merged |
| [#8770](https://github.com/agentscope-ai/QwenPaw/pull/8770) | Critical | Runtime hangs when chat submitted before background startup completes | PR open (size/XL) |
| [#9604](https://github.com/agentscope-ai/QwenPaw/issues/9604) / [#9606](https://github.com/agentscope-ai/QwenPaw/pull/9606) | Moderate | Random input focus loss in question_modal | Fix PR open |

### Moderate Issues

| Issue/PR | Type | Description | Status |
|----------|------|-------------|--------|
| [#9602](https://github.com/agentscope-ai/QwenPaw/issues/9602) | Moderate | `recall_history` only searches current session DB instead of all sessions | Open, needs triage |
| [#9598](https://github.com/agentscope-ai/QwenPaw/issues/9598) | Moderate | Random UI auto-refresh during streaming | Open |
| [#9603](https://github.com/agentscope-ai/QwenPaw/pull/9603) | Moderate | Shell tool truncates command output at 1 MiB (loses tracebacks/errors) | PR open |

**Stability Assessment:** The project has 3 confirmed critical bugs (2 with fixes merged/open), suggesting active remediation. The cron scheduling issue is particularly concerning for production deployments.

---

## 6. Feature Requests & Roadmap Signals

### Active Feature Requests

| Issue | Author | Summary | Community Interest |
|-------|--------|---------|-------------------|
| [#9527](https://github.com/agentscope-ai/QwenPaw/issues/9527) | djj532 | Task- and Phase-Driven Ephemeral Agent Teams — dynamic team assembly vs. static org charts | High (3 comments) |
| [#8476](https://github.com/agentscope-ai/QwenPaw/pull/8476) | jerry1993-tech | Per-job `thinking_level` control for cron jobs | PR in review |

**Roadmap Predictions:**
Based on PR activity and issue patterns, the next release likely focuses on:
1. **Stability fixes** — Cron validation, runtime initialization, UI stability
2. **Per-job reasoning budgets** — The `thinking_level` feature (#8476) appears mature for merging
3. **Shell tool improvements** — Bounded output handling for better error visibility
4. **Performance optimizations** — On-demand loading (#9597) and console memoization (#9557)

The ephemeral agent teams proposal (#9527) represents a significant architectural direction that may influence future versions but requires substantial design work.

---

## 7. User Feedback Summary

### Pain Points Reported

| Category | Issue | User Impact |
|----------|-------|-------------|
| **Cron reliability** | `--repeat-count` silently discarded | Enterprise users cannot trust scheduled jobs to terminate; risk of runaway jobs |
| **UI input stability** | Focus loss in text inputs | Poor UX; forces manual re-clicking every 5-15 seconds |
| **Cross-session search** | `recall_history` limited to current session | Contradicts documented behavior; breaks workflows relying on historical search |
| **Output truncation** | Shell tool cuts at 1 MiB | Critical debugging information (tracebacks) lost |

### Use Cases Observed

- **Scheduled job management**: Users rely heavily on cron functionality for production automation
- **Multi-session workflows**: Users maintain ~618 session databases, indicating complex long-running projects
- **Plugin ecosystem**: MCP tool permission management shows active plugin integration

**Satisfaction Indicators:** Active community contributions (5 first-time contributors noted today) suggest developer engagement despite bugs. The quick turnaround on #9604 (fix PR #9606 same day) indicates responsive maintenance.

---

## 8. Backlog Watch

### Issues Needing Maintainer Attention (>3 days old, no PR)

| Issue | Age | Summary | Priority |
|-------|-----|---------|----------|
| [#9527](https://github.com/agentscope-ai/QwenPaw/issues/9527) | 5 days | Task- and Phase-Driven Ephemeral Agent Teams — needs architectural discussion | High (feature direction) |
| [#9598](https://github.com/agentscope-ai/QwenPaw/issues/9598) | 1 day | UI auto-refresh — no fix PR yet | Medium |
| [#9602](https://github.com/agentscope-ai/QwenPaw/issues/9602) | 1 day | recall_history cross-session bug — no fix PR yet | Medium |

### Long-Running PRs

| PR | Age | Status | Notes |
|----|-----|--------|-------|
| [#8476](https://github.com/agentscope-ai/QwenPaw/pull/8476) | ~65 days | Open | Per-job reasoning control; awaiting review |
| [#8770](https://github.com/agentscope-ai/QwenPaw/pull/8770) | ~47 days | Open | Runtime startup fix; needs final review |

**Action Recommended:** Priority review for #8770 (runtime hang affecting user experience) and #8476 (feature close to ready).

---

*Digest generated from GitHub data for agentscope-ai/QwenPaw on 2027-01-02*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>Let me analyze this GitHub data for ZeroClaw project and create a structured project digest for 2027-01-02.

Key data points:
- Issues updated in last 24h: 26 (open/active: 20, closed: 6)
- PRs updated in last 24h: 50 (open: 45, merged/closed: 5)
- New releases: 0

Let me go through the issues and PRs to identify patterns, hot topics, bugs, and features.

**Latest Issues (Top by activity/comment count):**
1. #12422 - RFC: Scoped use of operator-managed outbound credentials (33 comments, OPEN)
2. #10780 - Restore proactive token-budget context compaction (8 comments, OPEN)
3. #10781 - Remove or implement inert context/history config keys (8 comments, OPEN)
4. #10976 - WhatsApp Web mentions broken (7 comments, OPEN)
5. #13522 - cron_run lacks recursion guard (6 comments, CLOSED)
6. #10673 - Persist failed ACP turns (6 comments, OPEN)
7. #9859 - distroless release image missing sh (5 comments, OPEN)
8. #9718 - Telegram duplicate messages (4 comments, CLOSED)
9. #12597 - Telegram voice message stuck (3 comments, CLOSED)
10. #13258 - Switch agent models live (3 comments, OPEN)
11. #12396 - history_pruning dead knobs (3 comments, OPEN)
12. #10339 - Shell V1 approval policy tracker (3 comments, OPEN)
13. #10570 - Memory continuity tracker (3 comments, OPEN)
14. #10405 - Session-scoped prompt attachments tracker (3 comments, OPEN)


15. #13898 - Remote config reload bug (2 comments, CLOSED)
16. #13266 - Mattermost file attachments (2 comments, OPEN)
17. #13881 - Stability tiers docs (1 comment, CLOSED)
18. #13896 - Daemon socket error to Fluent (1 comment, CLOSED)
19. #12483 - Windows test failure (1 comment, OPEN)
20. #10247 - Harden MCP custom-CA (1 comment, OPEN)
21. #12598 - WhatsApp quoted replies (1 comment, OPEN)
22. #12078 - Docs translation leftovers (0 comments, OPEN)

Looking at recent pull requests, there's an open issue flagged for security review—RUSTSEC-2026-0752—that needs attention. Beyond that, several feature and refactor PRs are in progress: Telegram text formatting extraction, goal mode improvements across a large codebase, web chat model separation, daemon file updates, and provider profile edits for RPC handling. The team is also adding Seltz web search, addressing provider profile handling, and working on memory chunking fixes.

Additional changes include extracting the SOP crate from runtime, fixing macOS CLI signing, preserving link enricher casing, defaulting streaming behavior, cleaning up dashboard tests, fixing web ComboBox menus, and correcting Gitea release parsing. One PR specifically addresses plugin recovery failure reporting, while another handles SOCKS5 credential decoding and a web style consolidation refactor.

The repository has no recent releases, though a couple of pull requests have been merged—one addressing the macOS CLI signing issue and another resolving the Telegram voice message handling problem. Security concerns are emerging: an active RUSTSEC advisory flagged today with high risk implications, a critical distroless image vulnerability missing the shell binary, and several high-priority issues including the cron recursion guard that's already been resolved, a memory chunking defect, and a Telegram duplicate messages bug that's been patched. Additional vulnerabilities include a webhook failure in the distroless release, a Telegram offset problem, and ACP turn persistence issues across the system.

Beyond the security landscape, the team is tackling several significant architectural changes: restoring proactive token-budget compaction, implementing shell V1 approval policies, enabling memory continuity in ACP sessions, adding session-scoped prompt attachments, integrating Seltz web search capabilities, and introducing live model switching on V4. Cross-cutting concerns involve removing inert context configuration knobs, fixing WhatsApp mentions, adding Mattermost file attachment relay, implementing quoted replies on WhatsApp, and resolving a web chat session picker that currently hides channel-backed sessions.

There's also a remote KVM microVM backend feature for the coding executor and documentation gaps around MCP custom CA hardening, Windows CI test failures, and translation inconsistencies in the web dashboard. The community is actively debating RFC scoped credential management and has filed a Corporate CLA issue.
</think>


# ZeroClaw Project Digest — 2027-01-02

## 1. Today's Overview

ZeroClaw continues to demonstrate high engineering velocity with **50 PR updates** and **26 issue updates** in the last 24 hours. The project shows strong activity across channels (Telegram, WhatsApp, Mattermost), web dashboard, runtime, and configuration subsystems. Notably, **5 PRs were merged/closed** today, including fixes for Telegram voice message handling and macOS CLI signing. The absence of a new release today follows a pattern of consolidating larger features (live model switching, SOP crate extraction) on `master` before packaging. A **new security advisory (RUSTSEC-2026-0752)** was flagged by CI, and several high-severity bugs remain open, suggesting the team is prioritizing regression stabilization alongside ongoing feature development.

---

## 2. Releases

**No new releases today.** The latest tagged release remains the previously shipped version. The project is in active pre-release development with major features (live model switching, SOP extraction, Goal Mode slice 4) staged on `master`.

---

## 3. Project Progress

### Merged/Closed PRs Today

| PR | Author | Description | Size |
|----|--------|-------------|------|
| [#13954](https://github.com/zeroclaw-labs/zeroclaw/pull/13954) | JordanTheJet | **fix(release): pass macOS CLI requirements inline to codesign** — Fixed `codesign -R` argument parsing by prefixing requirements with `=`; prevents the CLI from treating the policy text as a file path | XS |
| [#12597](https://github.com/zeroclaw-labs/zeroclaw/issues/12597) | Safal-Ghimire | **[Bug]: Telegram channel stops receiving messages when a voice message fails transcription** — Resolved via related fix ensuring offset advances on transcription failure | — |

### Active Development (Open PRs)

**Cross-cutting Architecture:**
- [#13665](https://github.com/zeroclaw-labs/zeroclaw/pull/13665) — **refactor(sop): extract crates/zeroclaw-sop from zeroclaw-runtime** (JordanTheJet, size:L) — Continues the crate split plan, moving SOP engine/approvals/triggers and calendar out of runtime
- [#11881](https://github.com/zeroclaw-labs/zeroclaw/pull/11881) — **feat(goal): account for provider attempts across Goal execution** (vrurg, size:XL, stacked) — Slice 4 of 17 for Goal Mode V1, now updated for latest upstream

**Web Dashboard & UX:**
- [#13912](https://github.com/zeroclaw-labs/zeroclaw/pull/13912) — **feat(web): separate chat model choices from agent defaults** (JordanTheJet, size:XL) — Lets operators test provider configs without overriding agent defaults
- [#13940](https://github.com/zeroclaw-labs/zeroclaw/pull/13940) — **refactor(web): consolidate shared styles and simplify Tailwind classes** (yanchenko, size:XL)
- [#13949](https://github.com/zeroclaw-labs/zeroclaw/pull/13949) — **fix(web): close ComboBox menus after selection** (yanchenko, size:S)
- [#13951](https://github.com/zeroclaw-labs/zeroclaw/pull/13951) — **fix(web): restore missing dashboard translations** (yanchenko, size:S)
- [#13952](https://github.com/zeroclaw-labs/zeroclaw/pull/13952) — **fix(ci): avoid duplicate dashboard test runs** (yanchenko, size:XS)

**Channel Improvements:**
- [#13956](https://github.com/zeroclaw-labs/zeroclaw/pull/13956) — **refactor(telegram): extract text formatting and chunking** (yanchenko) — Modularizes Markdown-to-HTML conversion and message chunking
- [#13955](https://github.com/zeroclaw-labs/zeroclaw/pull/13955) — **fix(channels): read ClawdTalk dial response from Telnyx data envelope** (kstanghere, size:S)
- [#13944](https://github.com/zeroclaw-labs/zeroclaw/pull/13944) — **feat(channels): default replies to partial streaming** (atheerium, size:XS) — `StreamMode` now defaults to `Partial` for editable drafts
- [#13953](https://github.com/zeroclaw-labs/zeroclaw/pull/13953) — **fix(channels): keep original casing of link-enricher titles** (pgqihere, size:XS)
- [#13947](https://github.com/zeroclaw-labs/zeroclaw/pull/13947) — **fix(channels/git): parse Gitea releases with created_at and published_at** (pgqihere, size:XS)

**Runtime & Config:**
- [#13387](https://github.com/zeroclaw-labs/zeroclaw/pull/13387) — **feat(daemon): expand bounded V4 file updates** (JordanTheJet, size:XL)
- [#13349](https://github.com/zeroclaw-labs/zeroclaw/pull/13349) — **fix(rpc): apply provider profile edits between turns** (JordanTheJet, size:XL)
- [#13778](https://github.com/zeroclaw-labs/zeroclaw/pull/13778) — **fix(runtime): refuse removed provider profile instead of using agent's key** (JordanTheJet, size:L)
- [#13950](https://github.com/zeroclaw-labs/zeroclaw/pull/13950) — **fix(memory): don't split datasheet chunks on # lines inside code fences** (pgqihere, size:XS)
- [#13945](https://github.com/zeroclaw-labs/zeroclaw/pull/13945) — **fix(plugins): report failed recovery finish after remove refusals** (atheerium, size:S)
- [#13943](https://github.com/zeroclaw-labs/zeroclaw/pull/13943) — **fix(config): percent-decode SOCKS5 proxy credentials for WebSockets** (pgqihere, size:XS)

**Tools & Providers:**
- [#13789](https://github.com/zeroclaw-labs/zeroclaw/pull/13789) — **feat(tools): add Seltz web search provider** (matteopietra, size:L) — Adds Seltz as opt-in `web_search_tool` provider

---

## 4. Community Hot Topics

### Most Active Discussions

**1. [RFC: Scoped use of operator-managed outbound credentials](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)** — 33 comments
- **Status:** Open | **Tags:** `needs-maintainer-review`, `type:rfc`, `topic:identity-access`
- **Author:** CastelloBrancoTecnologia | Created: 2026-11-14
- **Signal:** Strong community interest in security architecture for credential delegation. Operators want to authorize agents without exposing underlying credentials to models, chats, or skill text. This is a material security model change requiring maintainer sign-off.

**2. [Restore proactive token-budget context compaction](https://github.com/zeroclaw-labs/zeroclaw/issues/10780)** — 8 comments
- **Status:** Open | **Tags:** `priority:p1`, `status:in-progress`
- **Author:** danieliyahu1 | Created: 2026-09-11
- **Signal:** Users report that context compression was removed in v0.8.5, leaving only message-count trimming. Token-budget-driven compaction is missing, causing degraded behavior for long conversations.

**3. [Remove or implement inert context/history config keys](https://github.com/zeroclaw-labs/zeroclaw/issues/10781)** — 8 comments
- **Status:** Open | **Tags:** `priority:p2`, `status:in-progress`
- **Author:** danieliyahu1 | Created: 2026-09-11
- **Signal:** Multiple config knobs (`context_compression.*`, `keep_recent`, `collapse_tool_results`, `keep_tool_context_turns`) are inert—set by users expecting behavior but receiving none. Community wants either implementation or removal.

**4. [WhatsApp Web mentions broken both ways](https://github.com/zeroclaw-labs/zeroclaw/issues/10976)** — 7 comments
- **Status:** Open | **Tags:** `priority:p2`, `channel:whatsapp`
- **Author:** coderbuzz | Created: 2026-09-19
- **Signal:** Persistent channel-level bug affecting group usability. Inbound mentions arrive as bare JID digits; outbound mentions lack `mentionedJid`. Correlates with feature request [#12598](https://github.com/zeroclaw-labs/zeroclaw/issues/12598) for quoted replies.

**5. [cron_run lacks recursion/self-invocation guard](https://github.com/zeroclaw-labs/zeroclaw/issues/13522)** — 6 comments (CLOSED)
- **Status:** Closed | **Tags:** `risk:medium`
- **Author:** ikelvingo | Created: 2026-12-19
- **Signal:** Demonstrates real-world impact: daily prompt cron jobs triggered infinite loops when agents could call `cron_add`/`cron_update`/`cron_run` without depth caps.

**6. [Persist failed ACP turns on daemon RPC path](https://github.com/zeroclaw-labs/zeroclaw/issues/10673)** — 6 comments
- **Status:** Open | **Tags:** `priority:p1`, `risk:medium`, `channel:acp`
- **Author:** Audacity88 | Created: 2026-09-07
- **Signal:** Continues #9333/#9378 work; blocks ZeroCode Code pane functionality. Remaining slice of a long-running persistence bug across different code paths.

---

## 5. Bugs & Stability

Ranked by severity and recency:

| Severity | Issue | Description | Fix PR? |
|----------|-------|-------------|---------|
| **S1** | [#9859](https://github.com/zeroclaw-labs/zeroclaw/issues/9859) | **distroless release image missing `sh` breaks webhook** — `runtime.shell` fails; `/webhook` returns LLM request failure | None yet |
| **S1** | [#12597](https://github.com/zeroclaw-labs/zeroclaw/issues/12597) | **Telegram channel stops receiving on failed voice transcription** — offset never advances; all subsequent messages stuck | Merged |
| **S1** | [#10673](https://github.com/zeroclaw-labs/zeroclaw/issues/10673) | **Persist failed ACP turns on daemon RPC path (ZeroCode)** — workflow blocked for Code pane users | None yet |
| **S2** | [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) | **No proactive token-budget context compaction** — degraded behavior for long sessions | In progress |
| **S2** | [#13522](https://github.com/zeroclaw-labs/zeroclaw/issues/13522) | **cron_run recursion/self-invocation guard missing** — reported infinite loop case | Closed |
| **S2** | [#13898](https://github.com/zeroclaw-labs/zeroclaw/issues/13898) | **Remote config changes cannot reload daemon** — error references nonexistent `zeroclaw reload` | None yet |
| **S2** | [#9718](https://github.com/zeroclaw-labs/zeroclaw/issues/9718) | **Telegram delivers duplicate messages when model emits both tool_call and content** | Merged |
| **S3** | [#10976](https://github.com/zeroclaw-labs/zeroclaw/issues/10976) | **WhatsApp mentions broken inbound/outbound** | None yet |
| **S3** | [#12483](https://github.com/zeroclaw-labs/zeroclaw/issues/12483) | **Windows CI test `a_stopped_gateway_releases_its_port_before_its_drain_ends` fails consistently** | None yet |

### Security Advisory

**⚠️ [RUSTSEC-2026-0752 flagged](https://github.com/zeroclaw-labs/zeroclaw/issues/13934)** — CI advisory scan failed on 2027-01-01. High risk. Full advisory details pending from RUSTSEC; project team is notified via `github-actions[bot]`.

---

## 6. Feature Requests & Roadmap Signals

### High-Priority Feature Work In Progress

| Feature | Issue/PR | Author | Priority | Status |
|---------|----------|--------|----------|--------|
| Live model switching on V4 | [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) / [#13336](https://github.com/zeroclaw-labs/zeroclaw/pull/13336) | JordanTheJet | — | Merged |
| Shell V1 approval policy | [#10339](https://github.com/zeroclaw-labs/zeroclaw/issues/10339) | Audacity88 | P1 | Tracker open |
| Memory continuity for ACP sessions | [#10570](https://github.com/zeroclaw-labs/zeroclaw/issues/10570) | Audacity88 | P2 | Tracker open |
| Session-scoped prompt attachments | [#10405](https://github.com/zeroclaw-labs/zeroclaw/issues/10405) | Audacity88 | P2 | Tracker open |
| Seltz web search provider | [#13789](https://github.com/zeroclaw-labs/zeroclaw/pull/13789) | matteopietra | — | Open PR |

### New Feature Requests (Created Today)

- **[#13946](https://github.com/zeroclaw-labs/zeroclaw/issues/13946)** — **web chat session picker hides channel-backed sessions (Telegram, Slack...)** — Users cannot switch to Telegram sessions from the web dashboard after pairing
- **[#13942](https://github.com/zeroclaw-labs/zeroclaw/issues/13942)** — **Add opt-in remote KVM microVM backend for CodingCliExecutor (ChronoVM)** — Hardware-isolated Linux 6.12 execution without local Docker daemon
- **[#13266](https://github.com/zeroclaw-labs/zeroclaw/issues/13266)** — **Download and relay file attachments in Mattermost channel** — Users want the agent to access Mattermost file attachments

### Likely Near-Term Targets

Based on active PRs and tracker momentum:
1. **Goal Mode V1 completion** (currently slice 4/17)
2. **SOP crate extraction** (continuing crate split plan)
3. **Web dashboard model picker separation**
4. **Inert config key resolution** (either implement or remove)

---

## 7. User Feedback Summary

### Pain Points

| Theme | Evidence | Severity |
|-------|----------|----------|
| **Channel reliability** | WhatsApp mentions broken since September; Telegram duplicate messages and voice message stalls cause user-visible failures | High |
| **Config confusion** | Multiple inert knobs mislead users; context compaction missing since v0.8.5 | Medium |
| **Windows CI instability** | Consistent test failure erodes confidence in cross-platform support | Medium |
| **Documentation gaps** | Missing stability-tiers page; translation leftovers in French/Japanese/Spanish/Chinese catalogs | Low |
| **Remote session limitations** | Config changes from SSH cannot reload daemon; users must be on localhost | Medium |

### Positive Signals

- **Live model switching merged** — Community request from JordanTheJet shows strong user demand for runtime flexibility without restarts
- **New web streaming default** (`Partial` mode) — Users will see editable drafts during generation, improving perceived responsiveness
- **Third-party integration momentum** — Seltz web search provider, ClawdTalk Telnyx fix, and Mattermost file relay request indicate growing ecosystem

---

## 8. Backlog Watch

Issues requiring maintainer attention but without recent activity or fix PRs:

| Issue | Age | Priority | Gap |
|-------|-----|----------|-----|
| [#9859](https://github.com/zeroclaw-labs/zeroclaw/issues/9859) — distroless `sh` missing | ~5 months | P1 | No PR; blocks webhook functionality |
| [#10673](https://github.com/zeroclaw-labs/zeroclaw/issues/10673) — ACP turn persistence (daemon RPC) | ~4 months | P1 | No PR; blocks ZeroCode Code pane |
| [#10339](https://github.com/zeroclaw-labs/zeroclaw/issues/10339) — Shell V1 approval policy tracker | ~5 months | P1 | Implementation tracker open; needs coordinated PRs |
| [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) — token-budget compaction | ~4 months | P1 | In progress but not yet PR'd |
| [#10976](https://github.com/zeroclaw-labs/zeroclaw/issues/10976) — WhatsApp mentions | ~3.5 months | P2 | No PR; affects group usability |
| [#12483](https://github.com/zeroclaw-labs/zeroclaw/issues/12483) — Windows CI failure | ~1.5 months | S3 | No PR; consistent regression |
| [#12078](https://github.com/zeroclaw-labs/zeroclaw/issues/12078) — docs translation leftovers | ~2 months | Good first issue | 177 total entries across 4 languages |

---

*Digest generated from ZeroClaw (zeroclaw-labs/zeroclaw) activity on 2027-01-02. Data sourced from GitHub issue/PR metadata.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*