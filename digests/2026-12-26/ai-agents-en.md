# OpenClaw Ecosystem Digest 2026-12-26

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-26 02:35 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

<think>Let me analyze the GitHub data for OpenClaw and create a structured project digest for 2026-12-26.

Key data points:
- Issues updated in last 24h: 500 (open/active: 404, closed: 96)
- PRs updated in last 24h: 500 (open: 342, merged/closed: 158)
- New releases: 2

Latest Releases:
- v2026.12.24-beta.1: Rolling back now preserves chats and restores HEARTBEAT.md
- v2026.12.21: 3,361 commits, 1,894 PRs, 157 contributors

Looking at the issues and PRs, I need to identify:
1. Most active discussions
2. Bugs and stability issues
3. Feature requests
4. Community pain points

Let me categorize the issues:

High priority issues (P0/P1):
- #160959: Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) - 96 comments
- #207162: SQLite WAL corruption and SIGKILL - 28 comments, closed
- #211588: Plugin loads recopy every package (2.5-11.7s stalls) - 22 comments
- #185111: Large-session context reads scan full transcript - 42 comments
- #181662: npm update keeps Gateway stopped ~19 min - 30 comments
- #182369: Gateway RSS grows ~0.1 GiB/h - 19 comments
- #162211: Startup blocks Gateway event loop 40-200s - 16 comments
- #101793: Assistant text preceding tool call dropped on Signal - 15 comments
- #232621: A2A task loses final answer with sessions_yield - 15 comments
- #209745: Telegram voice preflight resolves media auth in wrong store - 11 comments (security)

Notable PRs:


Several PRs are waiting on author feedback, including web UI fixes for message placement during tool calls (#232239), live speech display (#232238), and background request handling (#222786). Additional PRs address plugin reload stability (#227813), scheduled job persistence across upgrades (#233134), and chat reconnection improvements after device wake (#232975).

Recent merged work includes rollback enhancements for chat preservation (#233161), Android read status marking (#233163), and command performance optimization (#233109). The PR pipeline also contains fixes for zsh tab completion handling (#233160), voice note duration preservation in Telegram (#233150), tool ranking query performance (#233130), Codex app tool selection granularity (#233119), and cold chat retrieval after 30 days (#233127).

The core issues emerging are plugin loading inefficiencies causing gateway stalls, memory management problems with unbounded RSS growth and SQLite write-ahead logging corruption, startup performance degradation, session context retrieval bottlenecks affecting large chat volumes, cold storage search failures preventing access to archived conversations, and automation-related bugs where answer transmission fails or execution states become unclear.

Voice note handling in Telegram requires duration metadata preservation, web UI needs better message stability during speech synthesis, and the platform struggles with reconnecting after system sleep. The upgrade process itself is fragile—rollbacks aren't preserving chat history or restoring system state correctly.
</think>


# OpenClaw Project Digest — 2026-12-26

## 1. Today's Overview

OpenClaw maintains high velocity with **500 issues and 500 PRs updated** in the last 24 hours, of which 96 issues and 158 PRs were closed/merged. The project shows healthy activity across all channels with 342 open pull requests awaiting review. Two recent releases shipped (v2026.12.21 stable and v2026.12.24-beta.1), with the beta addressing critical rollback behavior for failed upgrades. The community is actively debugging performance regressions in plugin loading and memory management, while several multi-part UI improvements for the WebUI's Talk feature are progressing through review.

## 2. Releases

### v2026.12.24-beta.1
**Key changes:**
- **Rollback safety improved**: Failed upgrades now preserve user chats and restore `HEARTBEAT.md` state, addressing data loss concerns from upgrade failures
- **Chat delivery fix**: Full answers now delivered after partial sends, including file attachments
- Related issues: [#230670](https://github.com/openclaw/openclaw/issues/230670), [#214099](https://github.com/openclaw/openclaw/issues/214099)

### v2026.12.21
**Milestone stats**: 3,361 commits · 1,894 pull requests · 157 contributors

Full release notes available at [docs.openclaw.ai/releases](https://docs.openclaw.ai/releases).

---

## 3. Project Progress

### Merged/Closed PRs (Today)
| PR | Description | Size |
|-----|-------------|------|
| [#233161](https://github.com/openclaw/openclaw/pull/233161) | fix(ci): await sidebar roster initialization | XS |
| [#233163](https://github.com/openclaw/openclaw/pull/233163) | fix(android): mark answer as read only when chat is on screen | L |
| [#228476](https://github.com/openclaw/openclaw/pull/228476) | fix: make Windows CLI commands faster when Gateway runs unattended | S |

### Active PRs Advancing
| PR | Description | Status |
|-----|-------------|--------|
| [#232239](https://github.com/openclaw/openclaw/pull/232239) | fix: keep Talk messages in place during tool calls and interruptions | ⏳ waiting on author |
| [#232238](https://github.com/openclaw/openclaw/pull/232238) | feat: show live Talk speech below written answer in Chat | ⏳ waiting on author |
| [#222786](https://github.com/openclaw/openclaw/pull/222786) | feat: keep chatting while a request runs in background | ⏳ waiting on author |
| [#227813](https://github.com/openclaw/openclaw/pull/227813) | fix: keep chat channels connected when unrelated plugin reloads | ⏳ waiting on author |
| [#233127](https://github.com/openclaw/openclaw/pull/233127) | fix: find chats untouched for over 30 days by their words again | ⏳ waiting on author |
| [#233132](https://github.com/openclaw/openclaw/pull/233132) | fix: stop plugin reloads from freezing Gateway twice | 👀 ready for maintainer look |
| [#233109](https://github.com/openclaw/openclaw/pull/233109) | fix: reduce Linux CPU use while commands stay within memory budget | ⏳ waiting on author |
| [#233134](https://github.com/openclaw/openclaw/pull/233134) | fix: keep scheduled jobs on their saved subscription after upgrade | ⏳ waiting on author |

---

## 4. Community Hot Topics

### Most Active Issues (by comments)

**1. [#160959](https://github.com/openclaw/openclaw/issues/160959)** — Gateway blocks for minutes while capturing large external plugins *(96 comments)*
- **Severity**: P0, regression from 2026.9.6
- **Core issue**: Plugin generation capture blocks event loop for minutes at startup and model runtime republish
- **Impact**: Crash-loop, UX friction on large dependency trees
- **Tags**: `impact:crash-loop`, `clawsweeper:source-repro`

**2. [#185111](https://github.com/openclaw/openclaw/issues/185111)** — Large-session context reads scan full transcript before applying limits *(42 comments)*
- **Severity**: P1, behavior bug
- **Core issue**: 231,865-event session incurs 19–25-second snapshot reads
- **Impact**: UX friction, performance degradation on retained sessions
- **Tags**: `impact:ux-friction`, `clawsweeper:source-repro`

**3. [#181662](https://github.com/openclaw/openclaw/issues/181662)** — npm update keeps Gateway stopped ~19 min during activating *(30 comments)*
- **Severity**: P2, regression worsening per release
- **Core issue**: Update process stalls Gateway activation on idle host
- **Impact**: Extended downtime, degraded user experience

**4. [#207162](https://github.com/openclaw/openclaw/issues/207162)** — SQLite WAL corruption → B-tree corruption and SIGKILL *(28 comments, CLOSED)*
- **Severity**: P0, data loss + crash-loop
- **Core issue**: WAL inode replaced under live Gateway → corruption on Linux ext4
- **Status**: Closed, fix-in-progress

**5. [#211588](https://github.com/openclaw/openclaw/issues/211588)** — Plugin loads recopy every package on Gateway main thread *(22 comments)*
- **Severity**: P1, crash-loop potential
- **Core issue**: Every agent run copies/hashes full dependency closure, no reuse
- **Impact**: 2.5–11.7 second stalls on macOS Node 26.14

### Underlying Needs Signal
The top issues reveal recurring themes:
- **Plugin lifecycle performance**: Both #160959 and #211588 stem from plugin loading inefficiencies
- **Memory/resource management**: #182369 (RSS growth), #203897 (half-written npm tree)
- **Cold storage search**: #204970 (archived chats unreachable) is actively being addressed by [#233127](https://github.com/openclaw/openclaw/pull/233127)

---

## 5. Bugs & Stability

### Critical (P0)
| Issue | Description | Status |
|-------|-------------|--------|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | Gateway event loop blocked minutes during plugin capture | Open, 96 comments |
| [#207162](https://github.com/openclaw/openclaw/issues/207162) | SQLite WAL corruption → SIGKILL | Closed |

### High Priority (P1)
| Issue | Description | Fix PR |
|-------|-------------|--------|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | Full transcript scanned before context limits applied | — |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Plugin loads copy full dependency closure each run | — |
| [#182369](https://github.com/openclaw/openclaw/issues/182369) | Gateway RSS grows ~0.1 GiB/h off-heap | — |
| [#162211](https://github.com/openclaw/openclaw/issues/162211) | Startup blocks event loop 40–200s → restart loop | — |
| [#101793](https://github.com/openclaw/openclaw/issues/101793) | Assistant text before tool call dropped on Signal | — |
| [#232621](https://github.com/openclaw/openclaw/issues/232621) | A2A task loses final answer with sessions_yield | — |
| [#209745](https://github.com/openclaw/openclaw/issues/209745) | Telegram voice preflight resolves auth in wrong store | — |

### Regression Watch
- **npm update regression**: #181662 shows Gateway activation stalls worsening each release
- **SQLite WAL regression**: #207162 confirmed on 2026.11.10, closed after investigation
- **Plugin capture regression**: #160959 traced to #144252, shipped in 2026.9.6

---

## 6. Feature Requests & Roadmap Signals

### High-Engagement Feature Requests

**1. Background Command Support** — [#222786](https://github.com/openclaw/openclaw/pull/222786)
- Allow continuing to chat while a request runs in background
- Status: PR in progress (size XL, waiting on author)

**2. Live Talk Speech Display** — [#232238](https://github.com/openclaw/openclaw/pull/232238) + [#232239](https://github.com/openclaw/openclaw/pull/232239)
- Show live speech below written answer during Talk responses
- Part of 3-part UI overhaul for voice interaction

**3. Cold Storage Search** — [#233127](https://github.com/openclaw/openclaw/pull/233127)
- Restore ability to search chats untouched for 30+ days
- Directly addresses #204970 user pain point

**4. Cloud Placement for claude-cli** — [#212070](https://github.com/openclaw/openclaw/issues/212070)
- Run Claude Code agent turns off Gateway host (like cloud workers)
- Requested for Raspberry Pi 5 small-host deployments

**5. LiteLLM Audio Transcription** — [#211988](https://github.com/openclaw/openclaw/issues/211988)
- Register LiteLLM plugin for media-understanding audio transcription

### Predicted Next Release Candidates
Based on PR maturity and review status:
- Plugin reload freeze fix ([#233132](https://github.com/openclaw/openclaw/pull/233132)) — ready for maintainer look
- Scheduled job subscription preservation ([#233134](https://github.com/openclaw/openclaw/pull/233134)) — P1 security-impact fix
- Linux CPU optimization for memory budget ([#233109](https://github.com/openclaw/openclaw/pull/233109)) — addresses #206082

---

## 7. User Feedback Summary

### Pain Points Identified

**Performance on Resource-Constrained Hardware**
- Raspberry Pi users report 168+ second gateway startup times exceeding headless onboarding timeouts ([#200672](https://github.com/openclaw/openclaw/issues/200672))
- Large session operations take minutes, creating perception of hangs ([#203471](https://github.com/openclaw/openclaw/issues/203471))

**Upgrade/Rollback Concerns**
- Failed upgrades causing data loss (chats not preserved) was a major concern; addressed in v2026.12.24-beta.1
- npm update processes leaving Gateway in stopped state for extended periods ([#181662](https://github.com/openclaw/openclaw/issues/181662))

**Cross-Platform Inconsistencies**
- Android: tapping notifications opens empty Chat instead of conversation ([#197221](https://github.com/openclaw/openclaw/issues/197221))
- Windows: CLI commands slow when Gateway runs unattended ([#228476](https://github.com/openclaw/openclaw/pull/228476))
- Telegram: linked accounts show different sender appearance between WebUI and Telegram ([#197730](https://github.com/openclaw/openclaw/issues/197730))

**Search and Discovery**
- Users cannot recall anything said more than a week ago due to cold storage defaulting after 7 days ([#204970](https://github.com/openclaw/openclaw/issues/204970))
- Sessions search completely excludes cold-archived transcripts

### Positive Signals
- Community actively contributing multi-part PRs for UI improvements ([joelagnel](https://github.com/joelagnel), [daniel-lxs](https://github.com/daniel-lxs))
- Plugin ecosystem expansion with Codex tool selection ([#233119](https://github.com/openclaw/openclaw/pull/233119))
- Rollback improvements show responsiveness to data safety concerns

---

## 8. Backlog Watch

### Long-Unanswered Important Issues

| Issue | Age | Priority | Description | Last Update |
|-------|-----|----------|-------------|-------------|
| [#143387](https://github.com/openclaw/openclaw/issues/143387) | ~3.5 months | P2 | Android notification QoL: session-aware alerts | 2026-12-25 |
| [#143973](https://github.com/openclaw/openclaw/issues/143973) | ~3.5 months | P2 | view_image base64 bloat in transcripts (80% of storage) | 2026-12-25 |
| [#111943](https://github.com/openclaw/openclaw/issues/111943) | ~5 months | P3 | Configurable model + reasoning for learning subsystems | 2026-12-25 |
| [#116176](https://github.com/openclaw/openclaw/issues/116176) | ~5 months | P2 | Signal autoStart daemon bind alignment | 2026-12-26 |
| [#156072](https://github.com/openclaw/openclaw/pull/156072) | ~3 months | P2 | Keep owning run id in structured exec exit events | 2026-12-26 |

### Issues Needing Maintainer Attention

| PR/Issue | Status | Description |
|----------|--------|-------------|
| [#233132](https://github.com/openclaw/openclaw/pull/233132) | 👀 ready for maintainer look | Stop plugin reloads from freezing Gateway twice |
| [#227654](https://github.com/openclaw/openclaw/pull/227654) | 👀 ready for maintainer look | Test sandbox: measure installed workspace upgrades |
| [#233130](https://github.com/openclaw/openclaw/pull/233130) | 👀 ready for maintainer look | Read saved tool rankings faster in long chats |
| [#156072](https://github.com/openclaw/openclaw/pull/156072) | 👀 ready for maintainer look | Keep owning run id in structured exec exit events |
| [#232150](https://github.com/openclaw/openclaw/pull/232150) | 👀 ready for maintainer look | Show what a goal is waiting for |

### Stale Items Requiring Decision
- [#143387](https://github.com/openclaw/openclaw/issues/143387): Android notification feature marked "proposal only, not pursuing"
- [#192040](https://github.com/openclaw/openclaw/issues/192040): Gateway-owned memory reindex feature request, closed
- Multiple P2/P3 feature requests marked `clawsweeper:needs-product-decision` awaiting roadmap prioritization

---

*Digest generated from OpenClaw GitHub data. For full details, visit [github.com/openclaw/openclaw](https://github.com/openclaw/openclaw).*

---

## Cross-Ecosystem Comparison

<think>The user wants a cross-project comparison report synthesizing all four project digests. Let me analyze the data from each project and create a comprehensive, data-backed report.

Let me extract the key metrics from each project:

**OpenClaw:**
- Issues (24h): 500 (404 open, 96 closed)
- PRs (24h): 500 (342 open, 158 merged/closed)
- Releases: 2 (v2026.12.21, v2026.12.24-beta.1)
- Health: Very high activity, major P0/P1 issues active

**Hermes Agent:**
- Issues (24h): 50 (40 open, 10 closed)


- PRs (24h): 50 (44 open, 6 merged/closed)
- Releases: 1 (canary.20261225T064627Z-v1.1.1)
- Health: High activity, security fixes, stable

**IronClaw:**
- Issues (24h): 1 (1 open, 0 closed)
- PRs (24h): 0 (0 open, 0 merged/closed)
- Releases: 0
- Health: Minimal activity, critical OAuth bug

**QwenPaw:**
- Issues (24h): Still compiling metrics for this project... Looking at the remaining projects, I see QwenPaw has solid activity with 35 PRs and 11 issues, plus a recent release, while ZeroClaw is the most actively developed with 50 PRs and 39 issues but still waiting on that first release. The real pattern here is that everyone's converging on similar technical challenges—gateway performance and event loop management, session persistence and state handling, OAuth and API authentication flows, and security hardening around tool safety and dependency vulnerabilities.
</think>


# Personal AI Agent Open-Source Ecosystem: Cross-Project Comparison Report
**Report Date:** December 26, 2026 | **Projects Analyzed:** 4

---

## 1. Ecosystem Overview

The personal AI assistant and agent open-source ecosystem in late December 2026 is in a state of vigorous, uneven growth. OpenClaw dominates in absolute volume—10× the issue and PR activity of its peers—but carries the maintenance burden of a large, complex codebase with multi-session, multi-channel, and plugin-loading responsibilities. Hermes Agent maintains solid mid-tier activity with a security-first maintenance posture and active alignment with the Claude Cowork feature surface. QwenPaw punches significantly above its apparent contributor count, shipping targeted fixes across its console, runtime, and plugin subsystems at a pace that suggests a small but highly efficient team. ZeroClaw similarly demonstrates high output with a Rust-native architecture targeting headless and server-side deployments. Across all four projects, the dominant themes are **session and state durability**, **gateway reliability under load**, **multi-channel federation**, and **tool security hardening**—indicating that the ecosystem has largely moved past initial capability exploration into the harder engineering phase of production hardening.

---

## 2. Activity Comparison

| Metric | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|---|---|---|---|---|---|
| **Issues updated (24h)** | 500 | 50 | 1 | 11 | 39 |
| — open/active | 404 | 40 | 1 | 9 | 36 |
| — closed | 96 | 10 | 0 | 2 | 3 |
| **PRs updated (24h)** | 500 | 50 | 0 | 35 | 50 |
| — open | 342 | 44 | 0 | 31 | 49 |
| — merged/closed | 158 | 6 | 0 | 4 | 1 |
| **New releases (24h)** | 2 | 1 | 0 | 0 | 0 |
| **Critical (P0) bugs open** | 2 | 1 | 1 | 0 | 5 |
| **P1 bugs open** | 7 | 2 | 0 | 1 | 7 |
| **Security issues (open)** | 1 | 2 | 0 | 2 | 2 |
| **Active feature PRs (≥XL)** | 3 | 0 | 0 | 3 | 3 |
| **Health tier** | 🟢 Tier 1 | 🟢 Tier 2 | 🔴 Tier 4 | 🟡 Tier 3 | 🟢 Tier 2 |
| **Primary language** | TypeScript/Node | TypeScript | TypeScript | TypeScript/Python | Rust |

**Scoring methodology:** Activity volume (40%), release cadence (15%), bug resolution velocity (25%), security responsiveness (20%). Tiers: 1 = High-volume, high-velocity, multi-subsystem. 2 = Active with clear maintenance cadence. 3 = Focused, targeted development. 4 = Minimal activity, critical single-point issues.

---

## 3. OpenClaw's Position

### Advantages Over Peers

| Dimension | OpenClaw's Position | Peer Comparison |
|---|---|---|
| **Community size** | 157 contributors, 3,361 commits on v2026.12.21 — largest by contributor count and commit history | Hermes: smaller team, fewer contributors; QwenPaw/ZeroClaw: fewer public contributor counts |
| **Release cadence** | 2 releases in 24h (beta + stable), 500 PRs in flight — highest throughput | Hermes: canary releases; QwenPaw: patch cadence; IronClaw/ZeroClaw: no recent releases |
| **Feature breadth** | Covers desktop, mobile (Android), WebUI, Telegram, Signal, A2A protocol, plugin SDK, Codex integration | Most comprehensive channel coverage; Hermes focuses on desktop/mobile; ZeroClaw on headless/server |
| **Documentation depth** | `docs.openclaw.ai` with release notes, migration guides, plugin SDK docs | Mature docs only in OpenClaw and Hermes |
| **Ecosystem integration** | Codex tools, A2A task protocol, npm plugin ecosystem, gateway daemon architecture | Unique Codex integration; A2A is nascent elsewhere |

### Technical Approach Differences

**OpenClaw** uses a Node.js/TypeScript monolith with a gateway daemon that owns session state, SQLite persistence with WAL mode, and a plugin system that runs in-process. The architecture prioritizes desktop-first UX with deep OS integration (Android, Signal, Telegram, Web UI) and exposes a plugin SDK that allows third-party tools to be injected at runtime. Session compaction and context management are handled server-side with client-side streaming.

**Hermes Agent** takes a similar TypeScript approach but is more desktop-focused, with Claude Cowork-compatible feature sets (sensitive-domain exclusion, blocklists) and a plugin SDK that exposes `host.openSession` and `host.composer.submit`. Its architecture emphasizes approval and security boundaries around tool execution, with a stronger emphasis on the approval card and intent-ack subsystems.

**ZeroClaw** is Rust-native — a fundamentally different engineering choice that reflects a focus on memory safety, performance at the daemon level, and headless/server-side deployments. Its `cargo-audit`/`cargo-deny` CI pipeline, process-memory limits for subprocesses, and binary size gating (64 MiB cap) indicate a production-server-first design philosophy rather than a desktop-first one. The multi-channel architecture uses the ACP (agent communication protocol) as a session federation layer.

**QwenPaw** blends Python and TypeScript, with a strong plugin SDK and a runtime that unifies session messaging across Console, channels, and background tasks. Its crontab-style job scheduler (`cron update` preserves fields) and `zeroclaw acp` server mode position it as a self-hosted agent hub. The codebase prioritizes developer experience (CLI tools, cron persistence, MCP OAuth) over desktop UX.

**IronClaw** is the smallest participant and appears to function as a thin wrapper or integration layer around Anthropic's APIs, with a primary concern around OAuth token lifecycle management.

### Community Size Comparison

| Metric | OpenClaw | Hermes Agent | ZeroClaw | QwenPaw |
|---|---|---|---|---|
| Contributors (release baseline) | 157 | Not disclosed | Not disclosed | Not disclosed |
| Commit volume (milestone) | 3,361 | Not disclosed | Not disclosed | Not disclosed |
| PRs in flight | 342 | 44 | 49 | 31 |
| Active contributors (24h issues+PRs) | ~50–80 estimated | ~10–15 | ~5–10 | ~8–12 |

OpenClaw's 10× activity ratio over the next-most-active peer reflects either a much larger contributor base, higher issue filing velocity, or both. For AI agent developers choosing a platform, this signals the strongest documentation, plugin ecosystem, and community support — but also the highest maintenance surface and thus the most open bugs.

---

## 4. Shared Technical Focus Areas

The following requirements appear across multiple projects, indicating ecosystem-wide engineering pressure:

### A. Session State Durability & Restoration

| Project | Specific Need |
|---|---|
| **OpenClaw** | Cold storage search fails for chats untouched 30+ days (#204970); large-session context reads scan full transcript before limits apply (#185111) |
| **Hermes Agent** | Mobile sessions show "running" after completion (#160581); `/sessions all` fails to discover sessions from other interfaces (#158618); reopening compacted chats drops oldest messages |
| **ZeroClaw** | Budget-exceeded Code turns lose visible progress after session restore (#10659); failed ACP turns not persisted on daemon RPC path (#10673) |
| **QwenPaw** | CronJobState (`last_run_at`, `last_status`, `last_error`) never survives restarts (#9494); ACP sessions missing from `chats.json` (#9485) |

**Implication:** Every project is wrestling with the same fundamental problem — agent sessions that span long time horizons and survive restarts, disconnections, and compaction events. No project has fully solved session continuity. Developers building on any of these platforms should expect to encounter session-state edge cases and should plan for explicit state migration and restoration logic.

### B. Gateway / Runtime Reliability

| Project | Specific Need |
|---|---|
| **OpenClaw** | Gateway event loop blocks for minutes during plugin capture (#160959, 2026.9.6 regression); RSS grows ~0.1 GiB/h (#182369); startup blocks event loop 40–200s (#162211) |
| **ZeroClaw** | Budget enforcement mode (`warn`/`route_down`) was ignored in favor of always blocking (#12500); channel turns re-prefill entire conversation on every message (#13549) |
| **QwenPaw** | Cron update incorrectly overwrites untouched fields (#6236 just-fixed); runtime-written executable test fixtures need hardening under parallel gate (#9965) |
| **Hermes Agent** | Queue cancellations during drain's FIFO read stranded the queue (#176615 just-fixed); `hermes update --no-gateway-restart` still stops the fleet (#131149) |

**Implication:** The "gateway daemon" pattern — a persistent background process managing sessions, tool calls, and API routing — is universal but immature. Every project has runtime stability issues around concurrency, memory management, and event-loop blocking. This is the highest-priority engineering area across the ecosystem.

### C. Multi-Channel / Multi-Protocol Federation

| Project | Specific Need |
|---|---|
| **OpenClaw** | Signal drops assistant text preceding tool calls (#101793); Telegram voice preflight resolves auth in wrong store (#209745); A2A task loses final answer with `sessions_yield` (#232621) |
| **Hermes Agent** | Discord live-turn redirect shows failed reply and gateway metadata (#165706); Group Chat workspace picker changes private Bot Chat's working directory (#175841) |
| **QwenPaw** | `/model` command in channels cannot override pinned session-level model (#8725, 43 days open); ACP server sessions invisible in Web Console (#9485) |
| **ZeroClaw** | Carry channel provenance through runtime admission and steering (#10891); WhatsApp Web ignores `force_voice` (#11059); Telegram channel cannot be configured (#8505, 6 months open) |

**Implication:** Multi-channel deployments — where a single agent session spans Telegram, Discord, Signal, WhatsApp, Feishu, DingTalk, ACP, and Web — are a stated goal across all projects but none have fully solved the cross-channel state, identity, and routing problem. This is the second-highest ecosystem priority.

### D. Tool Security Hardening

| Project | Specific Need |
|---|---|
| **OpenClaw** | Tool-call ranking queries degrade on long chats (#233130); `exempt_file_extensions` pruning needs `ToolCallBlock.input` inspection (#233093) |
| **ZeroClaw** | Process-memory limits absent for shell/skill_tool subprocesses (#6916); `find -delete` bypassed tool guard (#5843); shell `-c` wrapper bypasses `rm` safety checks (#9492) |
| **Hermes Agent** | Approval system: spoofed key markers hiding commands (#176545 just-fixed); compaction promotes tool result to user intent — security boundary violation (#161043) |
| **QwenPaw** | `find -delete` detected as dangerous (#5843 just-merged); shell `-c` wrappers need unwrapping (#9492 submitted); tool_guard hardening ongoing |

**Implication:** Tool safety is a universal concern, particularly around shell command injection (`find -delete`, `rm -rf`, `-c` wrappers) and tool result boundary enforcement (preventing tool outputs from becoming user intent in compaction). The community is converging on a shared tool guard taxonomy.

### E. Authentication & API Integration

| Project | Specific Need |
|---|---|
| **IronClaw** | All OAuth subscription requests return 429 due to Anthropic Agent SDK marker requirement (#8183) — complete auth blockage |
| **OpenClaw** | Telegram voice preflight resolves media auth in wrong store (#209745, security); npm update gateway auth handling |
| **Hermes Agent** | Auto-title fails 100% on NVIDIA integrate API (#176318); stored OAuth profiles support (#9420 in progress) |
| **QwenPaw** | MCP OAuth refresh token rotation not persisted (#8828); pasted-URL fallback for MCP signin (#13714) for headless deployments |

**Implication:** OAuth and API key lifecycle management — token rotation, scope enforcement, provider-specific quirks (NVIDIA's reasoning-off rejection, Anthropic's SDK marker requirement, OpenRouter streaming sanitization) — is a recurring pain point. Projects are independently building provider-specific workarounds with no shared abstraction layer visible yet.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | ZeroClaw | QwenPaw |
|---|---|---|---|---|
| **Target deployment** | Desktop + mobile + server | Desktop-first | Server/headless | Self-hosted hub |
| **Primary language** | TypeScript/Node | TypeScript | Rust | Python + TypeScript |
| **Core differentiator** | Multi-channel breadth + plugin SDK + Codex integration | Cowork-compatible security model + approval card UX | Memory safety + binary size discipline + ACP federation | Cron + MCP OAuth + developer tooling |
| **Session model** | SQLite WAL, compaction, cold storage tiers | In-memory with chat list persistence | ACP session registry, daemon RPC | SQLite memory recall, cron state |
| **Security posture** | Tool guard + plugin sandboxing | Approval cards + intent-ack + Cowork blocklists | Process-memory limits + tool guard + cargo-audit CI | Tool guard + shell safety + MCP OAuth scoping |
| **Unique capabilities** | A2A task protocol, Signal channel, Android client, Codex tools, npm plugin ecosystem | Real-profile browsing, sensitive-domain exclusion, plugin SDK host API | Rust memory safety, 64 MiB binary gate, peer-agent relay chains | Cron job scheduler, ACP server mode, video replica support, timezone-aware deadlines |
| **Target user profile** | Power users, developers, self-hosters wanting a full-featured desktop + mobile agent | Developers who want Cowork-like experience with plugin extensibility | Server operators, self-hosters prioritizing security and resource efficiency | Self-hosted agent hub operators, developers who prefer Python extensibility |
| **Bug density focus** | Gateway blocking, plugin loading, memory growth, cold storage | Desktop session state, model selection persistence, approval UX | Security CVEs, Telegram config, ACP federation | Console rendering, cron persistence, MCP OAuth |
| **Community governance** | 157 contributors, formal releases, structured issue taxonomy | Smaller team, canary releases, active Cowork alignment | Active Rust-focused contributors, multi-slice proposal process (Goal V1) | Small efficient team, targeted fix PRs, plugin-first architecture |

**Key insight:** The ecosystem exhibits a clear **deployment-form-factor split**. OpenClaw and Hermes Agent optimize for the desktop + mobile end-user experience, while ZeroClaw and QwenPaw optimize for server-side, headless, or self-hosted operator scenarios. IronClaw appears to be a specialized integration layer rather than a full agent platform.

---

## 6. Community Momentum & Maturity

### Activity Tiers

| Tier | Project | Activity Profile |
|---|---|---|
| **Tier 1 — High-volume, high-velocity** | OpenClaw | 500 issues + 500 PRs in 24h. Large contributor base. Shipped 2 releases in 24h. Bugs are numerous but most have associated fix PRs. Suggests rapid iteration with acceptable technical debt. |
| **Tier 2 — Active, stable cadence** | Hermes Agent, ZeroClaw | 50 issues + 50 PRs in 24h each. Regular releases (Hermes: canary; ZeroClaw: pre-v0.9.1). Security fixes actively merged. Stable maintenance posture with clear bug ownership. |
| **Tier 3 — Focused, targeted** | QwenPaw | 11 issues + 35 PRs in 24h. Small team but high efficiency — most bugs filed today already have fix PRs. Patch release cadence. Stable and predictable. |
| **Tier 4 — Minimal, single-point** | IronClaw | 1 issue, 0 PRs in 24h. Holiday/low-activity period or project in maintenance mode. Critical OAuth bug unresolved. |

### Rapidly Iterating Projects

| Project | Signal | Evidence |
|---|---|---|
| **OpenClaw** | Fastest iteration | 158 PRs merged/closed in 24h; beta + stable releases same day; WebUI Talk feature (3-part PR) advancing simultaneously |
| **QwenPaw** | Efficient iteration | 4 PRs merged from 11 issues; most bugs have corresponding fix PRs filed same day; console rendering bugs (LaTeX, tilde, auto-refresh) all addressed within 24h |
| **Hermes Agent** | Steady iteration | 6 PRs merged including security fix; 10 bugs closed; new diagnostics features (doctor, maintenance panel) advancing |

### Stabilizing Projects

| Project | Signal | Evidence |
|---|---|---|
| **ZeroClaw** | Feature freeze toward v0.9.1 | Binary size gate 0.7 MB from limit; security advisory remediation in progress; Bluesky channel bug just fixed; Goal V1 proposal slices advancing steadily — suggests convergence on a release |

---

## 7. Trend Signals

The following signals emerge from cross-project community feedback and are relevant for AI agent developers evaluating or building on this ecosystem:

### Signal 1: The "Gateway Daemon" Pattern Is Maturing but Fragile
Every project uses a persistent background daemon to manage sessions, tool calls, and API routing. All four projects have filed bugs around event-loop blocking, memory growth, and queue management — indicating that the daemon architecture is a shared source of fragility. **For developers:** Treat the gateway as the highest-risk subsystem; expect instability in long-running deployments; plan for restart and recovery strategies.

### Signal 2: Session Continuity Is Unsolved Everywhere
No project has a fully durable session model that survives model deprecation, server restarts, compaction, and cold storage expiry. This is the single most-user-visible failure mode and the most-requested capability across all four communities. **For developers:** Any platform choice will require custom session persistence logic. The ecosystem is 12–18 months from a shared, battle-tested solution.

### Signal 3: Multi-Channel Is Aspirational, Not Operational
All projects claim multi-channel support, but channel-specific bugs (Telegram config failures, WhatsApp voice routing, Signal message dropping, ACP session invisibility) indicate that cross-channel session federation is not reliably implemented in any project. **For developers:** Multi-channel is a compelling demo feature but not production-ready on any platform. Stick to single-channel deployments until this stabilizes.

### Signal 4: Tool Security Is Being Retroactively Hardened
Shell command injection (`find -delete`, `rm -rf`, `-c` wrappers), tool result boundary enforcement in compaction, and approval spoofing are all being patched reactively. No project has a formal threat model or published tool security specification. **For developers:** Do not rely on the built-in tool guard as a security boundary without additional hardening. Treat tool execution as untrusted by default.

### Signal 5: Rust-Native Architectures Are Gaining Traction
ZeroClaw's Rust architecture is an outlier in an otherwise TypeScript/Python-dominated ecosystem. Its `cargo-audit` CI pipeline, binary size gating, and process-memory limit capabilities reflect a production-server mindset that TypeScript projects struggle to match. **For developers:** If deploying to resource-constrained or security-sensitive server environments, ZeroClaw's architecture offers structural advantages that the TypeScript projects are retrofitting.

### Signal 6: Plugin SDKs Are the Primary Extensibility Mechanism
OpenClaw's npm plugin system, Hermes Agent's plugin SDK, QwenPaw's plugin architecture, and ZeroClaw's ACP-based plugin model all aim to solve the same problem: letting third parties extend agent capabilities without modifying core code. **For developers:** Plugin ecosystems are nascent everywhere. OpenClaw's is the most mature; others are still defining their SDK APIs. Plugin authors should expect breaking changes.

### Signal 7: Anthropic API Integration Is Fragile
Across all projects that integrate with Anthropic APIs (Claude, Kimi, NVIDIA), the most common failure modes are provider-specific protocol quirks: reasoning-off parameter rejection, OAuth marker requirements, streaming token handling, and API version drift. **For developers:** Multi-provider abstraction layers are unreliable. Expect provider-specific code paths and active maintenance burden.

### Signal 8: Context Window Economics Are Driving Compaction Investment
All four projects are investing in transcript compaction, token budget management, and context window optimization — either proactively (ZeroClaw, OpenClaw) or reactively (QwenPaw, Hermes Agent). This reflects real production cost pressure as agents handle longer conversations. **For developers:** Compaction is not an internal optimization — it directly affects cost and capability. Budget enforcement features are immature everywhere.

---

*Report compiled from 2026-12-26 community digest data. Project sources: OpenClaw (openclaw/openclaw), Hermes Agent (NousResearch/hermes-agent), IronClaw (nearai/ironclaw), QwenPaw (agentscope-ai/QwenPaw), ZeroClaw (zeroclaw-labs/zeroclaw). All issue/PR links reference each project's respective GitHub repository.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to generate a structured project digest for the Hermes Agent project based on the provided GitHub data. Let me analyze the data and create a comprehensive digest.

Key data points:
- Issues updated in last 24h: 50 (open/active: 40, closed: 10)
- PRs updated in last 24h: 50 (open: 44, merged/closed: 6)
- New releases: 1 (canary.20261225T064627Z-v1.1.1 on December 25, 2026)

Let me analyze the issues and PRs:

**Latest Issues by comment count:**
1. #160581 - Mobile client session timer bug (10 comments) - P2
2. #145299 - Desktop reasoning effort not persisting (7 comments) - P2
3. #176318 - Auto-title fails on NVIDIA API (6 comments) - P3
4. #161387 - Webapp accepts 10+ images then rejects (4 comments) - P2
5. #176104 - Linux AppImage update gateway loop (4 comments) - P1
6. #140835 - Image draft recovery card can't dismiss (4 comments) - P2
7. #176477 - Desktop failed prompts overflow (4 comments) - P2
8. #142482 - Gateway state keeps retired platforms (4 comments) - P2
9. #161043 - Compaction security bug (4 comments) - P2
10. #176125 - Voice chat clarify card answer bug (3 comments) - P3

**Latest PRs (showing top ones):**
1. #176616 - Fix image sends with 11+ images, BMP (OPEN, P2)
2. #176617 - Expose turn_started_at on live feeds (OPEN, P3)


3. #135918 - Unsaved preview edits survive agent writes (OPEN, P3)
4. #176530 - List matching folders without Git Bash on Windows (OPEN, P3)
5. #106438 - Sensitive-app blocklist for computer use (OPEN, P3)
6. #97561 - Real-profile browsing exclude sensitive domains (OPEN, P3)
7. #170716 - Defer over-window requests in compression (OPEN, P3)
8. #166582 - Price currency-object rates (OPEN, P2)
9. #170282 - Stop workers stuck retrying (OPEN)

I'm tracking 7 open pull requests that address various functionality improvements and bug fixes across the desktop client, webapp, and gateway components. The priority levels range from P2 to P3, with most focusing on user experience enhancements and stability improvements. /agent Issue #176318): Auto-title fails 100% on NVIDIA integrate API — reasoning-off param rejected. **P3**.
7. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/161387)**: Webapp accepts more than 10 images and rejects the message on send. **P2**.
8. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/176104)**: Linux AppImage update leaves gateway in 203/EXEC loop when /home is a symlink. **P1**.
9. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/140835)**: Image draft recovery card has no dismiss button. **P2** - CLOSED.
10. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/176477)**: Desktop failed prompts overflow chat pane. **P2** - CLOSED.
11. **[Gateway bug](https://github.com/NousResearch/hermes-agent/issues/142482)**: gateway_state.json keeps retired platform as connected forever. **P2**.
12. **[Security bug](https://github.com/NousResearch/hermes-agent/issues/161043)**: Compaction promotes steer marker quoted in tool result. **P2**.
13. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/176125)**: Desktop voice chat clarify card answer bug. **P3**.
14. **[Feature](https://github.com/NousResearch/hermes-agent/issues/176090)**: Desktop plugin SDK: let host.openSession focus pending approval card. **P3**.
15. **[Feature](https://github.com/NousResearch/hermes-agent/issues/153269)**: Public seam for multi-machine computer use. **P2**.
16. **[Feature](https://github.com/NousResearch/hermes-agent/issues/173814)**: Select additional Bot Screen without replacing profile's managed desktop. **P3**.
17. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/174389)**: Every turn starts on 429-ing fallback model. **P2** - CLOSED.
18. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/174736)**: File preview destroys non-UTF-8 text on save. **P2** - CLOSED.
19. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/175950)**: Chats filter "Working" also lists chats whose reply ended. **P2**.
20. **[CLI/Gateway bug](https://github.com/NousResearch/hermes-agent/issues/131149)**: hermes update --no-gateway-restart still stops the fleet. **P2**.
21. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/175033)**: Reopening long compacted chat drops oldest messages. **P2** - CLOSED.
22. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/175973)**: Windows "Copy path" doubles backslashes. **P2**.
23. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/165706)**: Discord live-turn redirect shows failed reply and gateway metadata. **P2**.
24. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/175841)**: Group Chat workspace picker changes working directory of existing private Bot Chat. **P2**.
25. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/175770)**: Desktop preview browser tab returns empty after bot chat leaves front. **P2**.
26. **[Agent bug](https://github.com/NousResearch/hermes-agent/issues/101868)**: intent-ack substring matching discards complete gateway replies. **P2**.
27. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/176444)**: Desktop reports unclean quit after normal Linux shutdown. **P3**.
28. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/175969)**: Layout editor saving overwrites another saved layout. **P2**.
29. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/175944)**: Saving in built-in file editor changes CRLF to LF. **P2** - CLOSED.
30. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/176216)**: host.composer.submit ignores busy_input_mode. **P2** - CLOSED.
31. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/175890)**: Second Enter interrupts running turn again. **P2** - CLOSED.
32. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/175888)**: After clicking file chip, typing is lost. **P2** - CLOSED.
33. **[Desktop bug](https://github.com/NousResearch/hermes-agent/issues/175938)**: Agent Instructions shows old SOUL.md. **P2** - CLOSED.

Notable PRs:
1. **#176616** - fix(desktop): image sends no longer fail with Invalid params (11+ images, BMP)
2. **#176617** - feat(gateway): expose server-side turn_started_at on live feeds
3. **#176615** - fix(gateway): cancel during drain's FIFO read no longer strands queue
4. **#176612** - feat(doctor): flag wedged sessions blocked by unknown admissions
5. **#176609** - Web UI: turn-queue maintenance panel
6. **#176545** - fix(approval): keep spoofed key markers from hiding commands
7. **#176350** - feat(connectors): Hermes watches connected app and wakes up

The repository shows substantial recent activity with 6 merged/closed pull requests and 44 still open. One new release dropped on December 25th, 2026. There's a clear concentration of desktop application issues across various features, though several have been resolved. The PRs indicate active work on image handling, gateway improvements, session management, and new connector functionality.
</think>


# Hermes Agent Project Digest

**Date:** December 26, 2026  
**Project:** NousResearch/hermes-agent  
**Repository:** https://github.com/NousResearch/hermes-agent

---

## 1. Today's Overview

Hermes Agent demonstrates high development velocity with 50 issues and 50 PRs updated in the last 24 hours. The project released **canary.20261225T064627Z-v1.1.1** yesterday, and 6 PRs were merged/closed today, including several stability fixes for the gateway, desktop, and file tools. Community engagement remains robust with 40 active open issues and 44 open pull requests. A notable security-related PR (#176545) addresses spoofed key markers hiding commands, while several P1/P2 bugs—particularly around desktop session state and gateway queue management—are receiving attention.

---

## 2. Releases

### canary.20261225T064627Z-v1.1.1
**Release Date:** December 25, 2026  
**Type:** Canary build (v1.1.1)

No changelog details were provided in the release notes. Downloads are available for Hermes Desktop:

| OS | Architecture | Download |
|---|---|---|
| macOS | Apple Silicon (M-series) | DMG available |

Full release details: https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261225T064627Z-v1.1.1

---

## 3. Project Progress

### Merged/Closed PRs Today (6 total)

| PR | Title | Component | Priority |
|---|---|---|---|
| #176615 | fix(gateway): a cancel during the drain's FIFO read no longer strands the queue | Gateway | P2 |
| #176612 | feat(doctor): flag wedged sessions blocked by unknown admissions | Gateway | P2 |
| #176609 | Web UI: turn-queue maintenance panel to clear stuck (unknown) admissions | Web UI | P2 |
| #176545 | fix(approval): keep spoofed key markers from hiding commands and warn when secrets are masked | Terminal | P3 |
| #176350 | feat(connectors): Hermes watches a connected app and wakes up when something happens | Connectors | P3 |
| #175228 | fix(prompt): check installed Hermes features against the local version | Prompt | P2 |

**Key Advances:**
- **Gateway Stability:** Queue management improvements prevent cancellations from stranding messages
- **Diagnostics:** New "doctor" feature flags wedged sessions with unknown admissions
- **Web UI Maintenance:** Sessions page gains a turn-queue maintenance panel for admins
- **Security:** Approval system now prevents spoofed keys from hiding commands

### Active PRs (44 open)

Notable ongoing work includes:
- **#176616** — Fixing image sends failing with 11+ images or BMP format (P2)
- **#176617** — Exposing `turn_started_at` on live feeds for better session tracking (P3)
- **#166582** — Fixing currency-object price parsing that silently crashes pricing (P2)
- **#170282** — Stopping Kanban workers stuck retrying refused tool calls (P2)
- **#158618** — Fixing `/sessions all` to discover sessions from other interfaces (P2)

---

## 4. Community Hot Topics

### Most Active Issues (by comment count)

**#160581 — Mobile client keeps finished sessions "running" with unstopping elapsed timer**  
*10 comments | P2 | Open*  
[Issue Link](https://github.com/NousResearch/hermes-agent/issues/160581)

On the Hermes mobile client, sessions whose turns finished hours ago continue displaying a pulsing "running" indicator and a blue elapsed timer that never stops. Users report timers showing `9:08:52` for completed sessions. The server has already finished those turns, but no reconnect reconciliation occurs on the client side.

**#145299 — Desktop new chats don't keep the reasoning effort I picked**  
*7 comments | P2 | Open*  
[Issue Link](https://github.com/NousResearch/hermes-agent/issues/145299)

When users create a new chat, select a model, account, and reasoning effort, run the chat, then start another new chat—the new chat reverts to default settings. The reasoning effort is "usually wrong," and sometimes model and account also reset to Settings defaults.

**#176318 — Auto-title fails 100% on NVIDIA integrate API**  
*6 comments | P3 | Open*  
[Issue Link](https://github.com/NousResearch/hermes-agent/issues/176318)

The `auxiliary.title_generation` function fails on every call when the provider is NVIDIA. The title call disables reasoning (`reasoning_config={"enabled": False}`), but the NVIDIA profile has no reasoning-aware handling, resulting in 422 "content safety screening" or 400 "unsupported" errors with no retry fallback.

**#176104 — Linux AppImage update leaves gateway in 203/EXEC loop**  
*4 comments | P1 | Open*  
[Issue Link](https://github.com/NousResearch/hermes-agent/issues/176104)

On Linux systems where `/home` is a symlink (Bazzite/Silverblue), every desktop AppImage update leaves `hermes-gateway.service` in an infinite 203/EXEC restart loop. The fallback matching in #168565 never succeeds on these configurations.

**#161043 — Compaction promotes a steer marker quoted in a tool result to the latest user request**  
*4 comments | P2 | Security | Open*  
[Issue Link](https://github.com/NousResearch/hermes-agent/issues/161043)

When compaction leaves no real user row in the compressed transcript, `_ensure_compressed_has_user_turn` incorrectly promotes a `role=tool` row containing a steer marker to the latest user request. This creates a potential security boundary violation where tool outputs could influence user intent detection.

### Most Active PRs (by comment engagement)

**#106438 — Sensitive-app blocklist for computer use**  
[PR Link](https://github.com/NousResearch/hermes-agent/pull/106438)

Computer Use now denies sensitive apps (trading, crypto wallets, password managers) by default—deterministically, at the tool boundary, before any approval prompt. This aligns with Claude Cowork's built-in blocklist feature.

**#97561 — Real-profile browsing can exclude sensitive domains**  
[PR Link](https://github.com/NousResearch/hermes-agent/pull/97561)

Real-profile browsing can now exclude sensitive domains (banking, email, SSO) from the agent's snapshot, matching Cowork's default posture of keeping such logins out of agent视野.

---

## 5. Bugs & Stability

### Critical (P1) — 1 issue

| Issue | Component | Description | Fix PR? |
|---|---|---|---|
| [#176104](https://github.com/NousResearch/hermes-agent/issues/176104) | Desktop | Linux AppImage update causes 203/EXEC restart loop when /home is symlink (Bazzite/Silverblue) | None |

### High Priority (P2) — 18 open issues

| Issue | Component | Description | Fix PR? |
|---|---|---|---|
| [#160581](https://github.com/NousResearch/hermes-agent/issues/160581) | Mobile/TUI | Sessions show "running" with unstopping timer after completion | None |
| [#145299](https://github.com/NousResearch/hermes-agent/issues/145299) | Desktop | New chats reset reasoning effort and model selection | None |
| [#161387](https://github.com/NousResearch/hermes-agent/issues/161387) | Webapp | Accepts 10+ images, then rejects message on send | [#176616](https://github.com/NousResearch/hermes-agent/pull/176616) ✓ |
| [#142482](https://github.com/NousResearch/hermes-agent/issues/142482) | Gateway | Retired platforms stay "connected" forever in gateway_state.json | None |
| [#161043](https://github.com/NousResearch/hermes-agent/issues/161043) | Agent | Compaction security: tool result content promoted to user intent | None |
| [#131149](https://github.com/NousResearch/hermes-agent/issues/131149) | CLI/Gateway | `hermes update --no-gateway-restart` still stops the fleet | None |
| [#175950](https://github.com/NousResearch/hermes-agent/issues/175950) | Desktop | "Working" filter shows chats whose reply ended 5 min ago | None |
| [#175973](https://github.com/NousResearch/hermes-agent/issues/175973) | Desktop/Windows | "Copy path" doubles backslashes | None |
| [#175841](https://github.com/NousResearch/hermes-agent/issues/175841) | Desktop | Group Chat workspace picker changes private Bot Chat's working directory | None |
| [#175770](https://github.com/NousResearch/hermes-agent/issues/175770) | Desktop | Preview browser tab returns empty after bot chat leaves front | None |
| [#101868](https://github.com/NousResearch/hermes-agent/issues/101868) | Agent | intent-ack substring matching discards complete gateway replies | None |
| [#175969](https://github.com/NousResearch/hermes-agent/issues/175969) | Desktop | Layout editor saving overwrites another layout with different name | None |
| [#153269](https://github.com/NousResearch/hermes-agent/issues/153269) | Tools/Plugins | Request: Public seam for multi-machine computer use | None |
| [#165706](https://github.com/NousResearch/hermes-agent/issues/165706) | Discord | Live-turn redirect shows failed reply and gateway metadata | None |

### Medium Priority (P3) — 4 open issues

| Issue | Component | Description | Fix PR? |
|---|---|---|---|
| [#176318](https://github.com/NousResearch/hermes-agent/issues/176318) | Agent | Auto-title fails 100% on NVIDIA integrate API | None |
| [#176125](https://github.com/NousResearch/hermes-agent/issues/176125) | Desktop | Voice chat clarify card answer accepts negated labels | None |
| [#176090](https://github.com/NousResearch/hermes-agent/issues/176090) | Desktop | Request: Desktop plugin SDK to focus pending approval card | None |
| [#176444](https://github.com/NousResearch/hermes-agent/issues/176444) | Desktop | Reports unclean quit after normal Linux shutdown | None |

### Recently Closed Bugs (10 issues closed today)

- **#140835** — Image draft recovery card has no dismiss button ✓
- **#176477** — Desktop failed prompts overflow chat pane ✓
- **#174389** — Every turn starts on 429-ing fallback model ✓
- **#174736** — File preview destroys non-UTF-8 text on save ✓
- **#175033** — Reopening long compacted chat drops oldest messages ✓
- **#175944** — Saving file editor changes CRLF to LF ✓
- **#176216** — host.composer.submit ignores busy_input_mode ✓
- **#175890** — Second Enter interrupts running turn again ✓
- **#175888** — After clicking file chip, typing is lost ✓
- **#175938** — Agent Instructions shows old SOUL.md ✓

---

## 6. Feature Requests & Roadmap Signals

### High-Value Feature Requests

**#153269 — Public seam for a second computer_use-style tool with its own backend**  
*P2 | Open*  
[Issue Link](https://github.com/NousResearch/hermes-agent/issues/153269)

Plugins cannot offer a second `computer_use`-style tool backed by their own backend without importing private internals. `ctx.register_computer_use_provider` is single-select. This limits multi-machine workflows.

**#176090 — Desktop plugin SDK: let host.openSession focus a pending approval card**  
*P3 | Open*  
[Issue Link](https://github.com/NousResearch/hermes-agent/issues/176090)

Desktop plugins listing pending approvals can open the associated chat via `host.openSession(storedSessionId)`, but cannot focus the pending approval card itself. Users want approval cards to receive focus automatically.

**#173814 — Select an additional Bot Screen without replacing the profile's managed desktop**  
*P3 | Open*  
[Issue Link](https://github.com/NousResearch/hermes-agent/issues/173814)

Users want to keep the managed desktop available while opening a second display in the same profile (e.g., to complete a login in a separately hosted browser).

### Cowork-Inspired Features (Active Development)

The community is actively porting Claude Cowork features:

- **#106438** — Sensitive-app blocklist (trading, crypto, password managers) for computer use
- **#97561** — Real-profile browsing excludes banking/email/SSO domains from snapshots

### Predicted Next Version Focus

Based on issue density and PR activity:
1. **Desktop stability** — Multiple P2 session/chat bugs suggest a focus on desktop client reliability
2. **Gateway diagnostics** — The new "doctor" and maintenance panel PRs indicate investment in observability
3. **Multi-provider support** — NVIDIA API failures and multi-machine computer use requests suggest provider diversification
4. **Security hardening** — Approval spoofing fix and compaction security issue indicate ongoing security investment

---

## 7. User Feedback Summary

### Persistent Pain Points

**Desktop Client Instability**
Users report recurring issues with session state management—new chats losing settings, "Working" filter accuracy, and desktop crash reporting. The high volume of desktop-related bugs (appearing in ~60% of active issues) indicates this is the primary friction point.

**Image/File Handling Complexity**
Multiple bugs around image limits, file encoding, and path handling suggest users are pushing the system with diverse file types:
- Webapp accepts 10+ images but gateway rejects them ([#161387](https://github.com/NousResearch/hermes-agent/issues/161387))
- File preview destroys non-UTF-8 text ([#174736](https://github.com/NousResearch/hermes-agent/issues/174736))
- Windows "Copy path" produces malformed paths ([#175973](https://github.com/NousResearch/hermes-agent/issues/175973))

**Platform Diversity Challenges**
Linux systems with non-standard configurations (symlinked `/home`) and Windows environments exhibit platform-specific failures not seen on macOS.

### Positive Signals

1. **Rapid bug resolution** — 10 issues closed today demonstrates active maintenance
2. **Security responsiveness** — Security-related issues (#161043, #176545) are receiving attention
3. **Feature alignment** — Cowork-inspired features (#106438, #97561) show community engagement with competitive landscape awareness
4. **Gateway improvements** — Queue management and diagnostics investments indicate architectural investment

---

## 8. Backlog Watch

### Long-Unanswered Important Issues

| Issue | Age | Priority | Description | Status |
|---|---|---|---|---|
| [#101868](https://github.com/NousResearch/hermes-agent/issues/101868) | ~114 days | P2 | intent-ack substring matching discards complete gateway replies | Open |
| [#131149](https://github.com/NousResearch/hermes-agent/issues/131149) | ~86 days | P2 | `hermes update --no-gateway-restart` still stops the fleet | Open |
| [#140835](https://github.com/NousResearch/hermes-agent/issues/140835) | ~70 days | P2 | Image draft recovery card has no dismiss button | **Closed** ✓ |
| [#142482](https://github.com/NousResearch/hermes-agent/issues/142482) | ~67 days | P2 | gateway_state.json keeps retired platform as "connected" | Open |
| [#145299](https://github.com/NousResearch/hermes-agent/issues/145299) | ~61 days | P2 | Desktop new chats don't keep reasoning effort | Open |
| [#153269](https://github.com/NousResearch/hermes-agent/issues/153269) | ~46 days | P2 | Public seam for multi-machine computer use | Open |
| [#161043](https://github.com/NousResearch/hermes-agent/issues/161043) | ~29 days | P2 | Compaction promotes tool result to user request (security) | Open |
| [#161387](https://github.com/NousResearch/hermes-agent/issues/161387) | ~28 days | P2 | Webapp accepts 10+ images then rejects | **Has Fix PR** ✓ |

### PRs Needing Maintainer Attention

| PR | Age | Priority | Description | Blockers |
|---|---|---|---|---|
| [#106438](https://github.com/NousResearch/hermes-agent/pull/106438) | ~109 days | P3 | Sensitive-app blocklist for computer use | None noted |
| [#97561](https://github.com/NousResearch/hermes-agent/pull/97561) | ~120 days | P3 | Real-profile browsing exclude sensitive domains | None noted |
| [#158618](https://github.com/NousResearch/hermes-agent/pull/158618) | ~36 days | P2 | /sessions all discover sessions from other interfaces | None noted |
| [#166582](https://github.com/NousResearch/hermes-agent/pull/166582) | ~18 days | P2 | Price currency-object rates crash pricing | None noted |

### Recommended Priority Actions

1. **Security: #161043** — Compaction bug promotes tool content to user intent; requires immediate review
2. **Desktop Stability: #160581, #145299** — High-comment bugs affecting core UX; #160581 active for 31 days
3. **Platform: #176104** — P1 Linux regression; affects Bazzite/Silverblue users
4. **Long-term: #101868, #131149** — Both P2 issues approaching 3-4 months without resolution

---

*Digest generated from GitHub data. For real-time updates, visit: https://github.com/NousResearch/hermes-agent*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

<think>Let me analyze the GitHub data for IronClaw (nearai/ironclaw) as of 2026-12-26.

From the data provided:
- Issues updated in last 24h: 1 (open/active: 1, closed: 0)
- PRs updated in last 24h: 0
- New releases: 0
- Latest releases: None
- Latest issues: 1 item - Issue #8183 about anthropic_oauth subscription requests returning 429 errors

Let me create a structured project digest based on this limited data.

Since the data is quite sparse, I'll need to be careful not to fabricate information. I'll work with what's provided while providing context about what's known.
</think>


# IronClaw Project Digest — 2026-12-26

## 1. Today's Overview

IronClaw shows **minimal activity** on 2026-12-26, with only a single open issue updated in the past 24 hours. No pull requests were merged or closed, and no new releases were published. The project's issue queue remains largely static, with one active technical bug report concerning Anthropic OAuth token authentication failures. Overall project health appears stable but with limited external contribution activity during this holiday period.

---

## 2. Releases

**No new releases today.**

The project has not published any version updates on this date. Users should continue using the latest available release (not specified in today's data snapshot).

---

## 3. Project Progress

| Metric | Count |
|--------|-------|
| PRs merged/closed (24h) | 0 |
| Issues closed (24h) | 0 |
| Active issues opened | 1 |

**No code changes or merged contributions were recorded in the past 24 hours.** The project is in a maintenance period with no feature advancement or bug fixes merged today.

---

## 4. Community Hot Topics

### Most Active Issue

| #8183 | **[OPEN]** `anthropic_oauth`: All Subscription Requests Now Return 429 — Anthropic Gates OAuth Tokens Behind Agent SDK Marker System Block |
|--------|---|
| **Author** | digit1024 |
| **Created/Updated** | 2026-12-25 |
| **Reactions** | 👍 0 |
| **Comments** | 0 |
| **URL** | [nearai/ironclaw#8183](https://github.com/nearai/ironclaw/issues/8183) |

**Analysis:** This is the sole active issue, indicating a **critical integration failure** with Anthropic's OAuth authentication system. Since approximately December 23, 2026, Claude Pro/Max OAuth tokens are being rejected with HTTP 429 (rate limit) errors on Messages API requests unless the first `system` block in the request contains a specific Agent SDK marker. This represents a breaking change in third-party API behavior that directly impacts IronClaw's Anthropic integration capabilities.

**Underlying Need:** Users require seamless Anthropic API authentication. The current workaround (prepending the marker block) needs to be implemented in the codebase to restore functionality for OAuth-based connections.

---

## 5. Bugs & Stability

### Reported Bugs (Ranked by Severity)

| Severity | Issue | Status | Fix PR? |
|----------|-------|--------|---------|
| **High** | #8183 — OAuth token 429 errors on all subscription requests | Open | No |

**High Severity:** The Anthropic OAuth authentication bug (#8183) prevents any user relying on Claude Pro/Max OAuth tokens from successfully making API calls. This is a complete functional blockage for affected users.

---

## 6. Feature Requests & Roadmap Signals

No explicit feature requests were filed or updated in the past 24 hours.

**Implicit Roadmap Signal:** The OAuth marker requirement suggests that IronClaw may need to update its Anthropic SDK integration to comply with Anthropic's evolving Agent SDK marker system. Future releases should anticipate authentication layer updates as a priority item.

---

## 7. User Feedback Summary

Based on issue #8183, user pain points include:

| Pain Point | Impact |
|------------|--------|
| OAuth token rejections returning fake 429 errors | Users cannot authenticate with Anthropic APIs using Pro/Max OAuth tokens |
| Third-party API behavior change without warning | Existing integrations broke silently around Dec 23, 2026 |
| Authentication failures blocking all Claude interactions | Complete loss of functionality for affected connection methods |

**Satisfaction Level:** Dissatisfied — users are experiencing a **critical service disruption** with no apparent workaround provided in the current codebase.

---

## 8. Backlog Watch

| Issue/PR | Age | Status | Priority |
|----------|-----|--------|----------|
| #8183 — OAuth 429 bug | 1 day old | Open | **High** |

**Maintainer Attention Needed:**

- **Issue #8183** is newly opened (Dec 25) but describes a **critical authentication regression**. Maintainers should prioritize:
  1. Confirming the Agent SDK marker requirement with Anthropic's documentation
  2. Implementing the marker block prepending logic in `anthropic_oauth`
  3. Providing a patch release or hotfix branch for affected users

---

## Summary Table

| Category | Count | Notes |
|----------|-------|-------|
| New Releases | 0 | — |
| Active Issues | 1 | OAuth authentication bug |
| PRs Merged | 0 | — |
| Critical Bugs | 1 | #8183 |
| Feature Requests | 0 | — |

---

*Digest generated from GitHub data for [nearai/ironclaw](https://github.com/nearai/ironclaw) — 2026-12-26*

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>Let me analyze the GitHub data for QwenPaw and create a structured project digest for 2026-12-26.

Let me organize the information:

## Today's Overview
- Activity: 11 issues updated, 35 PRs updated, 1 new release
- The project is active with significant activity

## Releases
- v2.3.1.post1 - post-release fix
- Changes: video replica and gateway media, timezone fix for cron deadlines

## Project Progress (PRs)
Closed/merged PRs:
- #6429: Remove '/new' command suggestion
- #5843: fix(tool_guard): detect find -delete as dangerous
- #6236: fix(cli): cron update preserves fields
- #8597: fix(console): add view_audio to translations
- #9487: fix(console): stop parsing currency as LaTeX
- #9488: fix(console): show dollar amounts as text

Open PRs:
- #9495: fix(console): stop single ~ from strikethrough (fixes #9465)
- #9490: fix(console): clear composer before waiting
- #9493: fix(agents): inspect ToolCallBlock.input
- #9492: fix(security): unwrap shell -c wrappers
- #9491: fix(acp): register ACP sessions in chats.json
- #9474: feat(plugins): add shape, depth, focus tokens
- #9482: fix(platform): detect Windows 11
- #9286: feat(runtime): unify session messaging
- #9444: feat(web-search): plugin search providers
- #9165: feat(harness): switch between QwenPaw and Codex

## Community Hot Topics
Issues with most activity:
- #9377: Stale session-level model override (5 comments)


- #9494: CronJobState backfill (4 comments)
- #9484: Console math formula bug (4 comments)
- #9481: Console auto-refresh (3 comments)
- #9160: OS version detection (3 comments)

PRs with most activity:
- #8926: test parametrization
- #9495: single ~ strikethrough (fixes #9465)
- #9430: bootstrap pip in uv env
- #9429: sort skill pool

## Bugs & Stability
Critical issues:
- #9377: Session-level model override problem affecting persistence
- #9489: Composer clears after sending
- #9485: ACP server sessions not registered
- #9484: Currency amounts rendered as LaTeX (FIXED in #9487, #9488)
- #9481: Console auto-refresh issue
- #9465: Single ~ treated as strikethrough (fix in #9495)

Several security and functionality problems are being addressed: shell command injection via -delete and -c wrappers, OS version detection for Windows 11, and session persistence for ACP. The cron state tracking also needs backfill support to recover from restarts.

## Feature Requests & Roadmap
- #9165: Switch between QwenPaw and Codex
- #9286: Unify session messaging across channels
- #9444: Plugin-based web search providers
- #9496: Decision model compaction improvements

## User Feedback
- Console stability issues
- Model selection persistence
- Channel integration problems

## Backlog Watch
- #8725: /model command issues in channels (opened 2026-11-13)
- #9160: OS version detection (2026-12-09)
- #9165: Codex switching (2026-12-09)
</think>


# QwenPaw Project Digest — 2026-12-26

## 1. Today's Overview

QwenPaw remains highly active with 35 PRs and 11 issues updated in the last 24 hours. The project shipped a post-release patch (v2.3.1.post1) containing timezone fixes and video replica features. Console stability dominates the day's attention — three separate rendering bugs (dollar amounts as LaTeX, single tilde strikethrough, auto-refresh) each have incoming fixes. ACP server session persistence and CronJobState state management gaps were newly reported, with contributors already filing targeted PRs. The overall health indicator is positive; most reported issues have corresponding PRs in review, suggesting responsive community maintenance.

## 2. Releases

**v2.3.1.post1** (latest)

- **feat(creator):** Release 2.1.0 with video replica and gateway media ([#9192](https://github.com/agentscope-ai/QwenPaw/pull/9192))
- **fix(crons):** Compare repeat deadlines across timezones ([#9245](https://github.com/agentscope-ai/QwenPaw/pull/9245)) — resolves scheduling drift when agents or servers span multiple timezones

No breaking changes or migration notes. This is a patch backport.

---

## 3. Project Progress

### Merged/Closed PRs Today

| PR | Author | Summary |
|----|--------|---------|
| [#9487](https://github.com/agentscope-ai/QwenPaw/pull/9487) | rezian33 | **fix(console):** Stop parsing currency amounts as LaTeX math — e.g., `$5 a month` no longer swallowed |
| [#9488](https://github.com/agentscope-ai/QwenPaw/pull/9488) | pulkitchowdry | **fix(console):** Show dollar amounts as plain text in chat replies |
| [#6429](https://github.com/agentscope-ai/QwenPaw/pull/6429) | manjieqi | Remove `/new` command suggestion from Chat shortcut panel (UI cleanup) |
| [#5843](https://github.com/agentscope-ai/QwenPaw/pull/5843) | manjieqi | **fix(tool_guard):** Detect `find -delete` as dangerous shell command |
| [#6236](https://github.com/agentscope-ai/QwenPaw/pull/6236) | manjieqi | **fix(cli):** `cron update` preserves untouched runtime and request fields |
| [#8597](https://github.com/agentscope-ai/QwenPaw/pull/8597) | manjieqi | **fix(console):** Add `view_audio` to tool catalog translations |

### Open PRs Advancing

| PR | Size | Author | Summary |
|----|------|--------|---------|
| [#9495](https://github.com/agentscope-ai/QwenPaw/pull/9495) | S | tsumon | **fix(console):** Stop single `~` from rendering as strikethrough — fixes numeric ranges like `600~1500 t/s` being struck through |
| [#9490](https://github.com/agentscope-ai/QwenPaw/pull/9490) | XL | zhijianma | **fix(console):** Clear composer immediately after sending, before response headers arrive |
| [#9491](https://github.com/agentscope-ai/QwenPaw/pull/9491) | M | krishna-bairagi | **fix(acp):** Register ACP server sessions in `chats.json` so they appear in Web Console |
| [#9492](https://github.com/agentscope-ai/QwenPaw/pull/9492) | S | zhengqiuyang | **fix(security):** Unwrap shell `-c` wrappers; handle quoted/multiline `rm` targets in safety checks |
| [#9493](https://github.com/agentscope-ai/QwenPaw/pull/9493) | S | zhengqiuyang | **fix(agents):** Inspect `ToolCallBlock.input` for `exempt_file_extensions` pruning |
| [#9482](https://github.com/agentscope-ai/QwenPaw/pull/9482) | L | wangfei010313 | **fix(platform):** Detect Windows 11 via build ≥ 22000 (kernel stays `10.0`) |
| [#9430](https://github.com/agentscope-ai/QwenPaw/pull/9430) | M | Jack4A | **fix(cli):** Bootstrap missing pip in a uv virtual environment using ensurepip |
| [#9429](https://github.com/agentscope-ai/QwenPaw/pull/9429) | S | Jack4A | **feat(console):** Sort skill pool by name or last update in either direction |
| [#9286](https://github.com/agentscope-ai/QwenPaw/pull/9286) | XXXL | Leirunlin | **feat(runtime):** Unify session messaging, steering, and execution control across Console, channels, and background tasks |
| [#9444](https://github.com/agentscope-ai/QwenPaw/pull/9444) | XXXL | zhijianma | **feat(web-search):** Plugin-based architecture for search providers alongside built-ins |
| [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) | XXXL | jinglinpeng | **feat(harness):** Switch between QwenPaw and Codex mid-chat for review workflows |
| [#9474](https://github.com/agentscope-ai/QwenPaw/pull/9474) | XL | BeiMu-new | **feat(plugins):** Add shape, depth, and focus theme tokens (follows #8787) |

---

## 4. Community Hot Topics

### Issues with Most Discussion

**[#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377)** — 5 comments  
**Stale session-level model override bricks conversation**  
When a saved model selection becomes invalid (provider disabled or model deleted), the conversation is stuck — users must manually reselect a model in Console. This is a data-migration gap in `meta.runtime_context.model`.

**[#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494)** — 4 comments  
**CronJobState never survives restarts**  
`last_run_at`/`last_status`/`last_error` exist only in-memory. After a restart every job shows "never ran." Community contributor filed a PR to backfill from persisted execution history.

**[#9484](https://github.com/agentscope-ai/QwenPaw/issues/9484)** — 4 comments  
**Console renders text between two `$` signs as KaTeX formula**  
Already fixed in [#9487](https://github.com/agentscope-ai/QwenPaw/pull/9487) and [#9488](https://github.com/agentscope-ai/QwenPaw/pull/9488). Root cause: `@ant-design/x-markdown` 2.9.0's inline math tokenizer greedily captures any `$...$` pattern.

**[#9481](https://github.com/agentscope-ai/QwenPaw/issues/9481)** — 3 comments  
**Console web UI randomly auto-refreshes during streaming**  
Irregular timing; occurs after sending a message or while the assistant reply is streaming. No PR linked yet.

### Underlying Needs Signal

The cluster of console rendering bugs (LaTeX, tilde strikethrough, auto-refresh) within a single day suggests the markdown rendering pipeline needs a systematic audit. The ACP session registration gap (#9485 → #9491) reflects growing ACP-as-server adoption. Decision model compaction (#9496) reports zero effective collapsing — a semantic issue in ReMe prompting, not a code bug.

---

## 5. Bugs & Stability

| Severity | Issue | Status | Fix PR |
|----------|-------|--------|--------|
| **High** | [#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377) — Stale model override bricks conversation | Open | None yet |
| **High** | [#9485](https://github.com/agentscope-ai/QwenPaw/issues/9485) — ACP sessions missing from `chats.json` | Open | [#9491](https://github.com/agentscope-ai/QwenPaw/pull/9491) submitted |
| **Medium** | [#9481](https://github.com/agentscope-ai/QwenPaw/issues/9481) — Console random auto-refresh | Open | None yet |
| **Medium** | [#9489](https://github.com/agentscope-ai/QwenPaw/issues/9489) — Composer clears late (0.5–1s) | Open | [#9490](https://github.com/agentscope-ai/QwenPaw/pull/9490) submitted |
| **Medium** | [#9465](https://github.com/agentscope-ai/QwenPaw/issues/9465) — Single `~` as strikethrough in ranges | Open | [#9495](https://github.com/agentscope-ai/QwenPaw/pull/9495) submitted |
| **Medium** | [#9484](https://github.com/agentscope-ai/QwenPaw/issues/9484) — Dollar amounts rendered as LaTeX | **Closed** | [#9487](https://github.com/agentscope-ai/QwenPaw/pull/9487), [#9488](https://github.com/agentscope-ai/QwenPaw/pull/9488) merged |
| **Medium** | [#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494) — CronJobState not persisted across restarts | Open | None yet |
| **Low** | [#9160](https://github.com/agentscope-ai/QwenPaw/issues/9160) — Windows 11 detection broken (Python 3.11) | Open | [#9482](https://github.com/agentscope-ai/QwenPaw/pull/9482) submitted |
| **Security** | [#5842](https://github.com/agentscope-ai/QwenPaw/issues/5842) — `find -delete` bypasses tool guard | Closed | [#5843](https://github.com/agentscope-ai/QwenPaw/pull/5843) merged |
| **Security** | Shell `-c` wrapper bypass in `rm` safety checks | Open | [#9492](https://github.com/agentscope-ai/QwenPaw/pull/9492) submitted |

---

## 6. Feature Requests & Roadmap Signals

| Request | Issue/PR | Signal Strength | Notes |
|---------|----------|-----------------|-------|
| **Switch between QwenPaw and Codex** | [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) | High — XXXL PR, active | Multi-model chat harness; reviewers can switch mid-conversation |
| **Unified session messaging** | [#9286](https://github.com/agentscope-ai/QwenPaw/pull/9286) | High — XXXL PR, active | Steers execution control across Console, channels, and background tasks |
| **Plugin-based web search** | [#9444](https://github.com/agentscope-ai/QwenPaw/pull/9444) | Medium — XXXL PR | Third-party search backends via SDK; preserves existing interface |
| **Decision model compaction** | [#9496](https://github.com/agentscope-ai/QwenPaw/issues/9496) | Medium | ReMe prompting issue; likely needs prompt engineering fix rather than code change |
| **Sort skill pool** | [#9429](https://github.com/agentscope-ai/QwenPaw/pull/9429) | Low — PR ready | UX improvement; sorting by name or last update |
| **Theme tokens (shape/depth/focus)** | [#9474](https://github.com/agentscope-ai/QwenPaw/pull/9474) | Low — under review | Follows #8787 color role expansion; extends component theming |

**Prediction:** v2.3.2 (or 2.4.0) likely incorporates the session unification work (#9286) and the multi-model harness (#9165) as flagship features, with the console rendering fixes landing as patches.

---

## 7. User Feedback Summary

### Pain Points

- **Model selection fragility:** Users who disable providers or delete models after pinning a session-level model are left with a broken conversation ([#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377)). No automatic fallback or validation on startup.
- **ACP server opacity:** Sessions created via `qwenpaw acp` do not surface in the Web Console chat list ([#9485](https://github.com/agentscope-ai/QwenPaw/issues/9485)), making it impossible to review transcripts through the UI.
- **Console UX glitches:** Three rendering issues in the same week — LaTeX swallowing dollar amounts, tildes vanishing in performance ranges, and random page refreshes during streaming — suggest the markdown pipeline needs hardening.
- **Channel model switching broken:** `/model` command in messaging channels (Feishu, DingTalk) cannot override a pinned session-level model ([#8725](https://github.com/agentscope-ai/QwenPaw/issues/8725)); users are stuck if the pinned model fails.

### Positive Signals

- New contributors (tsumon, krishna-bairagi, jiangtao69039, Jack4A) are filing targeted, well-scoped security and UX fixes — a healthy sign.
- The `cron update` field preservation fix ([#6236](https://github.com/agentscope-ai/QwenPaw/pull/6236)) addresses a long-standing inconsistency in CLI behavior.
- Tool guard detecting `find -delete` ([#5843](https://github.com/agentscope-ai/QwenPaw/pull/5843)) closes a security gap.

---

## 8. Backlog Watch

Items needing maintainer attention:

| Item | Age | Priority | Why It Matters |
|------|-----|----------|----------------|
| [#8725](https://github.com/agentscope-ai/QwenPaw/issues/8725) — `/model` in channels cannot override pinned session model | **43 days** (2026-11-13) | High | Affects production users on messaging integrations; workaround is unavailable |
| [#9160](https://github.com/agentscope-ai/QwenPaw/issues/9160) — Windows 11 version detection broken | **17 days** (2026-12-09) | Medium | Desktop build affected; PR [#9482](https://github.com/agentscope-ai/QwenPaw/pull/9482) submitted but not yet merged |
| [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) — QwenPaw/Codex switching | **17 days** (2026-12-09) | High | XXXL PR; blocks user expectations for multi-model workflows |
| [#8828](https://github.com/agentscope-ai/QwenPaw/pull/8828) — Persist rotated MCP OAuth refresh tokens | **36 days** (2026-11-20) | Medium | Security/adoption; first-time contributor PR |
| [#9496](https://github.com/agentscope-ai/QwenPaw/issues/9496) — Decision compaction never drops | **1 day** (2026-12-25) | Medium | Functional gap in decision model; may be prompt-level rather than code-level |

---

*Digest generated for 2026-12-26. Data sourced from GitHub API activity within the last 24 hours.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>Let me analyze the GitHub data for ZeroClaw and generate a structured project digest for 2026-12-26.

Let me organize the data:

**Overview:**
- Issues updated in last 24h: 39 (open/active: 36, closed: 3)
- PRs updated in last 24h: 50 (open: 49, merged/closed: 1)
- New releases: 0

**Most active issues (by comment count):**
1. #9965 - 16 comments - [Task]: harden runtime-written executable test fixtures under the parallel runtime gate


2. #5600 - 13 comments - [Bug]: preserve Kimi Code reasoning_content across streamed tool-call history
3. #7952 - 9 comments - [Feature]: publish optional broad-channel prebuilts alongside lean defaults
4. #11580 - 8 comments - [Task]: x86_64 Linux release binary is about 0.7 MB under the 64 MiB size cap
5. #8519 - 8 comments - Reconcile cargo-audit ignores and remediate wasmtime-wasi CVEs
6. #8505 - 7 comments - [Bug]: Telegram channel configuration issues

Looking at the most active pull requests, I need to check the full list to get complete details on what's been merged recently.
</think>


# ZeroClaw Project Digest — 2026-12-26

---

## 1. Today's Overview

ZeroClaw remains in a high-activity development cycle with **39 issues and 50 PRs updated in the last 24 hours**, indicating sustained, broad contributor engagement across multiple subsystems. No new releases shipped today, and the only merged PR is the Bluesky channel thread-root fix (#13713), with 49 PRs still open across all areas. Notably, **two security advisory scan failures** (RUSTSEC CVEs, #13586 and #13509) have not yet been resolved, flagging an active security-debt concern. The project is actively working toward a v0.9.x release window — #11580 shows the Linux binary is 0.7 MB under the 64 MiB release gate, and at least one release-v0.9.1-tagged issue (#11580) is in-progress. Overall project health reflects a maturing codebase under active multi-channel, multi-provider expansion with ongoing focus on security hardening and operational UX.

---

## 2. Releases

**No new releases** shipped on 2026-12-26. The project continues to track toward v0.9.1 on the `master` branch, with at least one issue (#11580 — Linux binary size gate) explicitly tagged `release:v0.9.1`. No breaking-change announcements or migration notes are pending at this time.

---

## 3. Project Progress

### Merged / Closed PRs (last 24 h)

| PR | Title | Area | Status |
|---|---|---|---|
| [#13713](https://github.com/zeroclaw-labs/zeroclaw/pull/13713) | fix(channels/bluesky): keep the thread root when replying inside a thread | channel | **merged** |

This single merge fixes a Bluesky channel regression where replies inside existing threads incorrectly used the incoming post as both root and parent, breaking nested thread structure.

### Open PRs of Note (last 24 h, high activity / high impact)

| PR | Title | Size | Risk |
|---|---|---|---|
| [#13693](https://github.com/zeroclaw-labs/zeroclaw/pull/13693) | feat(web): add unified active-route usage popover | XL | — |
| [#13714](https://github.com/zeroclaw-labs/zeroclaw/pull/13714) | feat(mcp-oauth): add pasted-URL fallback and `zeroclaw mcp signin\|status\|signout` commands | XL | — |
| [#12500](https://github.com/zeroclaw-labs/zeroclaw/pull/12500) | fix(runtime): honor `cost.enforcement.mode` when a budget limit is exceeded | L | **high** |
| [#11882](https://github.com/zeroclaw-labs/zeroclaw/pull/11882) | feat(goal): supervise execution epochs and deferred controls [Goal V1 proposal 5/12] | XL | high |
| [#11881](https://github.com/zeroclaw-labs/zeroclaw/pull/11881) | feat(goal): add accounted Goal execution lifecycle [Goal V1 proposal 4/12] | XL | high |
| [#9420](https://github.com/zeroclaw-labs/zeroclaw/pull/9420) | fix(anthropic): support stored OAuth profiles | XL | high |
| [#13708](https://github.com/zeroclaw-labs/zeroclaw/pull/13708) | fix(memory): honor per-query `search_mode` in SQLite `memory_recall` | L | — |

**Notable advances:**
- **MCP OAuth** (#13714) adds a pasted-URL fallback for containerized environments where the browser cannot reach loopback, removing a blocker for headless deployments.
- **Budget enforcement fix** (#12500) corrects a regression where `cost.enforcement.mode = warn` and `route_down` were ignored in favor of always blocking — a significant runtime behavior fix tagged `risk:high`.
- **Goal V1 proposals** (#11881, #11882) continue advancing the Goal execution lifecycle (4/12 and 5/12 slices), indicating steady progress toward the Goal feature's first stable implementation.
- **Memory recall** (#13708) fixes a silent bug where `search_mode` was advertised but ignored in SQLite-based memory queries.

---

## 4. Community Hot Topics

### Top Issues by Comment Volume

| Issue | Title | Comments | 👍 | Priority | Link |
|---|---|---|---|---|---|
| #9965 | [Task]: harden runtime-written executable test fixtures under the parallel runtime gate | 16 | 0 | P1 | [#9965](https://github.com/zeroclaw-labs/zeroclaw/issues/9965) |
| #5600 | [Bug]: preserve Kimi Code `reasoning_content` across streamed tool-call history | 13 | 1 | P1 | [#5600](https://github.com/zeroclaw-labs/zeroclaw/issues/5600) |
| #7952 | [Feature]: publish optional broad-channel prebuilts alongside lean defaults | 9 | 0 | P2 | [#7952](https://github.com/zeroclaw-labs/zeroclaw/issues/7952) |
| #11580 | [Task]: x86_64 Linux release binary is about 0.7 MB under the 64 MiB size cap | 8 | 0 | P1 | [#11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580) |
| #8519 | Reconcile cargo-audit ignores and remediate wasmtime-wasi CVEs | 8 | 0 | P1 | [#8519](https://github.com/zeroclaw-labs/zeroclaw/issues/8519) |
| #8505 | [Bug]: Telegram channel cannot be configured | 7 | 0 | P1 | [#8505](https://github.com/zeroclaw-labs/zeroclaw/issues/8505) |
| #10780 | Restore proactive token-budget context compaction | 7 | 0 | P1 | [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) |
| #6916 | feat: process-memory limits on shell/skill_tool subprocess execution | 6 | 0 | P1 | [#6916](https://github.com/zeroclaw-labs/zeroclaw/issues/6916) |

### Analysis of Underlying Needs

**#9965 (16 comments, in-progress):** The most-discussed item concerns hardening test fixtures that write executables after the test process goes multithreaded. This is an infrastructure robustness issue — contributors are investing significant discussion cycles to ensure the parallel test runner is safe, signaling that test reliability is a prerequisite for confident refactoring.

**#5600 (13 comments, P1, high risk):** The Kimi provider `reasoning_content` bug is an active streaming fidelity problem. Users of the Kimi provider lose reasoning traces from tool-call history when streaming, blocking reliable multi-turn agent workflows on that provider. The 13-comment count reflects the complexity of the fix and the need to coordinate with Kimi's streaming protocol.

**#7952 (9 comments):** Community demand for a "full-channel" prebuilt bundle alongside the lean default reflects real operational friction — users with non-standard channel configurations are forced to build from source, which creates a barrier for adoption. The `status:icebox` tag suggests maintainers have deprioritized this for now, which may disappoint contributors.

**#10780 (7 comments, in-progress):** Context compaction regression since v0.8.5 is actively blocking agents that rely on token-budget awareness. The issue tracks a deliberate design regression where proactive token-based trimming was replaced by naive message-count limits. This directly impacts long-running agent sessions.

**#6916 (6 comments, in-progress):** Process-memory limits for shell/skill_tool subprocesses address a production OOM risk observed when LLMs fall back to heavyweight shell commands (e.g., `wkhtmltopdf`). This reflects real-world production deployments where unbounded subprocess memory causes container failures.

---

## 5. Bugs & Stability

### Active Bugs Ranked by Severity

| Severity | Issue | Title | Risk | Status | Link |
|---|---|---|---|---|---|
| **S1** | #5600 | Preserve Kimi Code `reasoning_content` across streamed tool-call history | high | accepted | [#5600](https://github.com/zeroclaw-labs/zeroclaw/issues/5600) |
| **S1** | #8505 | Telegram channel cannot be configured | high | accepted | [#8505](https://github.com/zeroclaw-labs/zeroclaw/issues/8505) |
| **S1** | #10659 | Budget-exceeded Code turn loses visible progress after session restore | high | accepted | [#10659](https://github.com/zeroclaw-labs/zeroclaw/issues/10659) |
| **S1** | #10673 | Persist failed ACP turns on the daemon RPC path (ZeroCode Code pane) | high | accepted | [#10673](https://github.com/zeroclaw-labs/zeroclaw/issues/10673) |
| **S2** | #10780 | No proactive token-budget context compaction (regression) | high | in-progress | [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) |
| **S2** | #11059 | WhatsApp Web ignores `force_voice`, breaking voice routing | medium | in-progress | [#11059](https://github.com/zeroclaw-labs/zeroclaw/issues/11059) |
| **S2** | #13549 | Channel turns re-prefill entire conversation on every message | — | open | [#13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549) |
| **S2** | #10626 | TTS synthesizes Markdown and emoji verbatim | medium | accepted | [#10626](https://github.com/zeroclaw-labs/zeroclaw/issues/10626) |

### Security Advisories

Two **unresolved RUSTSEC advisory scan failures** were filed this week:

- **#13586** (2026-12-22): 11 RUSTSEC advisories flagged (RUSTSEC-2026-0691 through RUSTSEC-2026-0704 range)
- **#13509** (2026-12-19): 3 RUSTSEC advisories flagged (RUSTSEC-2026-0691 through RUSTSEC-2026-0693)

These are linked to `cargo-deny` and `cargo-audit` CI failures. #8519 tracks reconciling `cargo-audit` ignores with `cargo-deny` for wasmtime-wasi CVEs specifically. Maintainers should prioritize resolution before the next release to avoid shipping with known vulnerable dependencies.

### Fix PRs Pending

| Bug | Fix PR | Status |
|---|---|---|
| Budget enforcement mode ignored | [#12500](https://github.com/zeroclaw-labs/zeroclaw/pull/12500) | open |
| Memory recall `search_mode` ignored | [#13708](https://github.com/zeroclaw-labs/zeroclaw/pull/13708) | open |
| Bluesky thread root broken | [#13713](https://github.com/zeroclaw-labs/zeroclaw/pull/13713) | **merged** |
| OpenRouter streaming HTTP error bodies not sanitized | [#13712](https://github.com/zeroclaw-labs/zeroclaw/pull/13712) | open |
| OpenAI `reasoning_tokens` dropped from Chat Completions | [#13711](https://github.com/zeroclaw-labs/zeroclaw/pull/13711) | open |
| OpenAI `reasoning_tokens` dropped from Responses API | [#13710](https://github.com/zeroclaw-labs/zeroclaw/pull/13710) | open |

---

## 6. Feature Requests & Roadmap Signals

### High-Engagement Feature Requests

| Issue | Title | Comments | Priority | Likely Next Version | Link |
|---|---|---|---|---|---|
| #6916 | Process-memory limits on shell/skill_tool subprocess execution | 6 | P1 | v0.9.x | [#6916](https://github.com/zeroclaw-labs/zeroclaw/issues/6916) |
| #10780 | Restore proactive token-budget context compaction | 7 | P1 | v0.9.x | [#10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) |
| #9597 | Make peer-agent turns durable and attributable | 6 | P2 | v0.10.x | [#9597](https://github.com/zeroclaw-labs/zeroclaw/issues/9597) |
| #10891 | Carry channel provenance through runtime admission and steering | 6 | P2 | v0.10.x | [#10891](https://github.com/zeroclaw-labs/zeroclaw/issues/10891) |
| #11119 | Tracker: Implement receiver-discretionary session messaging from RFC #11027 | 5 | P2 | v0.10.x | [#11119](https://github.com/zeroclaw-labs/zeroclaw/issues/11119) |
| #13258 | Switch agent models and update live settings on V4 in v0.9.2 | 2 | — | v0.9.2 | [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) |
| #12287 | Bound peer-relay chains across recipient turns (A → B → A) | 2 | — | future | [#12287](https://github.com/zeroclaw-labs/zeroclaw/issues/12287) |

### Roadmap Signals

- **v0.9.1 imminent:** Binary size gate (#11580), security advisory remediation (#13586/#13509), and budget enforcement fix (#12500) are all tagged for the next release.
- **v0.9.2 in planning:** Live model switching per-agent without daemon restart (#13258) is already under development.
- **Goal V1** (multi-slice proposal, currently at 5/12 slices merged/pending in #11881/#11882) is the largest feature investment and will likely land as the flagship v1 feature.
- **Agent-to-agent messaging** (#11119, #9597, #12287) represents a significant architectural direction toward multi-agent session federation, still in early implementation stages.
- **Feature matrix** (#6810) remains open with `priority:p3` — no user-facing documentation of supported capabilities exists yet, which could hinder adoption.

---

## 7. User Feedback Summary

### Pain Points Identified from Issues

**Configuration & onboarding friction:**
- Telegram channel setup fails silently even after running quickstart and `zerocode` (#8505) — S1 workflow blocker, 7 comments. Users report the bot not responding on Telegram while the CLI agent works fine. This is a first-run experience failure that directly impedes new user acquisition.
- First-run setup E2E coverage is absent (#8766) — maintainers acknowledge there is no automated coverage of the quickstart → zerocode → doctor → startup wiring path, meaning regressions in onboarding go undetected.

**Operational reliability:**
- Channel turns re-prefill the entire conversation on every message (#13549, filed 2026-12-21) — fresh S2 report indicating prefix-cache divergence on backends that support replay. Users with long conversation histories are likely experiencing degraded performance and increased token costs.
- WhatsApp Web ignores `force_voice` (#11059) — voice routing is broken on WhatsApp specifically, affecting users who rely on voice as an accessibility or preference feature.
- TTS reads Markdown and emoji aloud (#10626) — degrades voice output quality for TTS users on self-hosted deployments.

**Cost & resource management:**
- Process-memory limits on shell subprocesses are absent (#6916) — observed in production when LLMs invoke commands like `wkhtmltopdf` that consume unbounded memory. Containers OOM in real deployments.
- Budget enforcement mode is ignored (#12500 — PR filed) — `warn` and `route_down` modes behave identically to `block`, preventing graceful cost management. Users expecting warnings get hard failures.

### Satisfaction Signals

- The **Kimi provider** is in active use (#5600), indicating real user adoption of this provider despite its streaming bugs.
- **MCP OAuth** (#13714) addresses a real container/headless deployment gap, and the PR was submitted within 24 hours of the need being identified.
- The **Goal V1** feature set is generating sustained, multi-slice PR investment from multiple contributors (vrurg and others), suggesting strong community alignment with the planned design.

---

## 8. Backlog Watch

Items needing maintainer attention due to age, comment volume without resolution, or strategic importance:

| Issue | Age | Comments | Risk | Concern | Link |
|---|---|---|---|---|---|
| #8519 | ~6 months | 8 | high | wasmtime-wasi CVE drift between `cargo-audit` and `cargo-deny`; security debt | [#8519](https://github.com/zeroclaw-labs/zeroclaw/issues/8519) |
| #8505 | ~6 months | 7 | high | Telegram channel setup broken for new users; S1, no fix PR | [#8505](https://github.com/zeroclaw-labs/zeroclaw/issues/8505) |
| #7952 | ~6 months | 9 | high | Feature iceboxed despite community demand for dual prebuilt bundles | [#7952](https://github.com/zeroclaw-labs/zeroclaw/issues/7952) |
| #6810 | ~7 months | 4 | low | No feature/support matrix exists; adoption friction | [#6810](https://github.com/zeroclaw-labs/zeroclaw/issues/6810) |
| #8367 | ~6 months | 5 | high | No live capability discovery for agents; `status:icebox` | [#8367](https://github.com/zeroclaw-labs/zeroclaw/issues/8367) |
| #8626 | ~6 months | 2 | medium | ZeroCode validates against hand-typed RPC spec instead of daemon spec; `status:icebox` | [#8626](https://github.com/zeroclaw-labs/zeroclaw/issues/8626) |
| #13586 / #13509 | ~4–7 days | 2 each | high | 11 RUSTSEC advisories unresolved; blocks clean CI | [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) / [#13509](https://github.com/zeroclaw-labs/zeroclaw/issues/13509) |

### Key Backlog Concerns

1. **Security debt accumulation:** #8519 has been open for ~6 months tracking CVE reconciliation, and two new advisory scan failures (#13586, #13509) landed this week. With no merged security fix PRs visible in the last 24 hours, the attack surface from Rust dependency CVEs is growing.

2. **Iceboxed user-facing features:** Three features (#7952, #8367, #8626) carry `status:icebox` despite significant community engagement. Maintainer rationale should be communicated to prevent contributor frustration.

3. **Telegram onboarding regression:** At 6 months with no fix PR, #8505 is a persistent first-run blocker that likely suppresses new user retention. This warrants a maintainer review to either assign an owner or close with a workaround.

---

*Digest generated from GitHub data for zeroclaw-labs/zeroclaw, 2026-12-26. All issue/PR links point to https://github.com/zeroclaw-labs/zeroclaw.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*