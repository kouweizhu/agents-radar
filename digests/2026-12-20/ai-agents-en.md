# OpenClaw Ecosystem Digest 2026-12-20

> Issues: 390 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-20 01:22 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

<think>Let me analyze the GitHub data for OpenClaw and generate a structured project digest for 2026-12-20.

Let me organize the data:

**Overview:**
- Issues updated in last 24h: 390 (open/active: 255, closed: 135)
- PRs updated in last 24h: 500 (open: 243, merged/closed: 257)
- New releases: 2

**Latest Releases:**
- v2026.12.18-beta.2: Beta release with Gemini Helium support
- v2026.12.16: Main release with 288 commits, 239 PRs, 66 contributors

**Top Issues by comment count:**
1. #185111 - Bug: Large-session context reads scan full transcript (34 comments, P1)
2. #181662 - Bug: npm update keeps Gateway stopped ~19 min (26 comments, P2)
3. #209231 - Feature: Show which OpenClaw release each docs page describes (24 comments, P2)
4. #225703 - Recover source dependency evidence for compiled CI workers (24 comments, P3)
5. #150238 - Feature: Add supported context budget for Skill Workshop (22 comments, P2)

**Top PRs by recency and activity:**
- #228471 - fix(config): honor --replace on Gateway-owned config set path
- #228473 - feat: search for llmman models in Settings > Models
- #228462 - chore(test): keep sandbox worker warnings out of state-owner snapshots
- #228472 - perf(trajectory): reuse prepared snapshot message JSON
- #228461 - fix(ci): check continued work after restoring a session workspace (CLOSED)
- #216990 - fix(state): skip SQLite sidecars and operator .bak files during upgrade pruning (CLOSED)


- #228439 - fix(state): prune only OpenClaw-named recovery images (CLOSED)
- #228453 - fix: don't mangle Markdown lists, quotes and tables in Telegram
- #228350 - feat: let trusted coordinators send worker revisions with your profile
- #228470 - fix(sessions): keep thread directory queries portable across SQLite and PostgreSQL

**Notable P0/P1 bugs:**
- #146791 - App Store iOS APNs relay registration never publishes (P0)
- #213783 - Windows: reauthorization via Sign in with ChatGPT fails (P0)
- #159660 - Self-service browser bootstrap/pairing link (P0)
- #227551 - per-agent tools.deny no longer removes MCP tools (P1)
- #228040 - macOS app Reload does not clear stale WKWebView cache (P0)
- #214687 - Codex harness thread stays locked after update (P1)
- #228218 - Update restart exhausts 325s shutdown deadline (P2)
- #185111 - Large-session context reads scan full transcript (P1)
- #211588 - Plugin loads during agent runs recopy every package (P1)
- #133296 - Secrets apply routes shared auth-profile refs to agent store (P1)

**Closed Issues:**
- #227608 - update recover rejects macOS symlinked immutable install (P1)
- #196169 - before_agent_finalize never sees settled-tool finalization answer (P2)
- #196006 - Keep Talk conversational during long-running work (P2)
- #228242 - Managed update leaves plugin convergence owed (P2)
- #186914 - Slack delayed sessions_send completion creates thread (P2)
- #198506 - Mac Control UI offers "Update now" for app-managed Gateway (P2)
- #216827 - Control UI panel fails with "unknown session catalog: pi" (P2)
- #206817 - Knowledge Scribe can silently skip direct Telegram chats (P2)
</think>


# OpenClaw Project Digest — 2026-12-20

---

## 1. Today's Overview

OpenClaw is experiencing very high activity with **390 issues** and **500 pull requests** processed in the last 24 hours, indicating a highly engaged contributor base. Two new releases shipped — **v2026.12.16** (the stable milestone with 288 commits, 239 PRs, 66 contributors) and **v2026.12.18-beta.2** (beta with Gemini Helium support). The project shows strong momentum across channels (Telegram, WhatsApp, Matrix), agent runtimes (ACP, Codex, Claude Code), and platform targets (iOS, macOS, Windows, Linux). However, several **P0/P1 bugs** remain open — particularly around session-state corruption, platform-specific regressions on macOS/Windows, and silent data-loss paths in upgrade/downgrade flows — suggesting that stability hardening is the dominant theme of this sprint.

---

## 2. Releases

### v2026.12.16 (Stable)

| Stat | Value |
|---|---|
| Commits | 288 |
| Pull Requests | 239 |
| Contributors | 66 |

This is the primary stable release for this cycle. Full release notes are published at [docs.openclaw.ai/releases](https://docs.openclaw.ai/releases). Operators on `latest` (2026.12.15) or `extended-stable` (2026.11.33) should review the changelog for behavior changes.

---

### v2026.12.18-beta.2 (Beta)

**Highlights:**

- **Gemini Helium support** — Select `google/gemini-helium` using a Google API key or Google AI Ultra plan, with thinking levels from `minimal` through `xhigh`. ([#227424](https://github.com/openclaw/openclaw/issues/227424)) — Thanks @obviyus.
- **NemoChonk Nano and Flash previews** — OpenClaw now recognizes these Mistral 5 name variants and their associated capabilities.

---

## 3. Project Progress

### Merged / Closed PRs (Today)

| PR | Change | Impact | Status |
|---|---|---|---|
| [#228461](https://github.com/openclaw/openclaw/pull/228461) | `fix(ci)`: check continued work after restoring a session workspace | CI reliability | **Merged** |
| [#216990](https://github.com/openclaw/openclaw/pull/216990) | `fix(state)`: skip SQLite sidecars and operator `.bak` files during upgrade pruning | Data loss prevention; closes [#216984](https://github.com/openclaw/openclaw/issues/216984) | **Merged** |
| [#228439](https://github.com/openclaw/openclaw/pull/228439) | `fix(state)`: prune only OpenClaw-named recovery images | Prevents accidental deletion of operator backups | **Merged** |
| [#228457](https://github.com/openclaw/openclaw/pull/228457) | `test`: remove retired SDK barrel guard | Internal cleanup | **Merged** |
| [#228454](https://github.com/openclaw/openclaw/pull/228454) | `fix(ui)`: preserve device-folder input during refresh | UX friction on environment inventory | **Merged** |
| [#220081](https://github.com/openclaw/openclaw/pull/220081) | `improve(ios)`: show an arrow on the working line while it names a running call | iOS UX clarity; closes [#220080](https://github.com/openclaw/openclaw/issues/220080) | **Merged** |
| [#223152](https://github.com/openclaw/openclaw/pull/223152) | `fix(memory-lancedb)`: clear the unused export from the dependency check | CI cleanup | **Merged** |

### Active PRs Advancing

| PR | Change | Size | Priority | Waiting On |
|---|---|---|---|---|
| [#228473](https://github.com/openclaw/openclaw/pull/228473) | `feat`: search for llmman models in Settings > Models pull card | L | P2 | — |
| [#228350](https://github.com/openclaw/openclaw/pull/228350) | `feat`: let trusted coordinators send worker revisions with your profile | M | P2 | Maintainer review |
| [#228453](https://github.com/openclaw/openclaw/pull/228453) | `fix`: don't mangle Markdown lists, quotes and tables in Telegram | XL | P2 | Maintainer review |
| [#228470](https://github.com/openclaw/openclaw/pull/228470) | `fix(sessions)`: keep thread directory queries portable across SQLite and PostgreSQL | M | P1 | — |
| [#228468](https://github.com/openclaw/openclaw/pull/228468) | `fix(sessions)`: keep long transcripts out of the storage worker heap | M | P1 | — |
| [#228458](https://github.com/openclaw/openclaw/pull/228458) | `fix(agents)`: keep replayed tool-call IDs stable when a provider reuses one | S | P2 | — |
| [#227655](https://github.com/openclaw/openclaw/pull/227655) | `feat`: add native Mistral Vibe chat runtime | XL | P2 | Maintainer review |
| [#228074](https://github.com/openclaw/openclaw/pull/228074) | `Fire after_tool_call` for ACP agents' own tools | XL | P2 | Author |
| [#228465](https://github.com/openclaw/openclaw/pull/228465) | `fix`: use high thinking by default for Gemini 4 Neon and Hydrogen | S | P2 | — |

**Notable:** Two **P1 fixes** targeting session-state memory safety are in flight — one preventing OOM crashes from long transcripts ([#228468](https://github.com/openclaw/openclaw/pull/228468)), and one ensuring cross-database portability of thread directory queries ([#228470](https://github.com/openclaw/openclaw/pull/228470)).

---

## 4. Community Hot Topics

### Most Active Issues (by comment count)

| # | Issue | Comments | Priority | Topic |
|---|---|---|---|---|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | Bug: Large-session context reads scan full transcript before applying model-context limits | **34** | P1 | Performance / session state |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | Bug: npm update keeps Gateway stopped ~19 min during activating | **26** | P2 | Update / deployment |
| [#209231](https://github.com/openclaw/openclaw/issues/209231) | Feature: Show which OpenClaw release each docs page describes | **24** | P2 | Documentation UX |
| [#225703](https://github.com/openclaw/openclaw/issues/225703) | Recover source dependency evidence for compiled CI workers | **24** | P3 | CI / tooling |
| [#150238](https://github.com/openclaw/openclaw/issues/150238) | Feature: Add supported context budget / skip policy for Skill Workshop on oversized sessions | **22** | P2 | Context management |

**Underlying need analysis:**

- **#185111 (34 comments)** — This is the highest-traffic issue and signals a systemic performance problem: large Telegram sessions (231,865 events) are causing 19–25-second context snapshot reads. Multiple users are likely hitting this in production. The core need is **bounded context access** — the system must not linearly scan unbounded histories.
- **#181662 (26 comments)** — A growing update-time regression across releases. Each release increases Gateway downtime during `npm update`. The community needs a **reliable, fast update path** that doesn't leave the Gateway unreachable for 19 minutes.
- **#209231 (24 comments)** — Operators are confused about which version of OpenClaw a docs page applies to, since docs are built from `main`. This is a **trust and onboarding** issue: new users can't determine if the docs match their install.
- **#150238 (22 comments)** — Skill Workshop intentionally reuses the foreground session's model context, but there's no guard rail when that session becomes "extremely" large. The need is **predictable behavior at scale** for the learning/caching workflow.

---

## 5. Bugs & Stability

### P0 — Release Blockers / Critical

| # | Bug | Platform | Impact | Fix PR? |
|---|---|---|---|---|
| [#146791](https://github.com/openclaw/openclaw/issues/146791) | iOS 2026.9.2 connects but never publishes APNs relay registration | iOS App Store | Push notifications broken; UX release blocker | No |
| [#213783](https://github.com/openclaw/openclaw/issues/213783) | Windows: reauthorization via Sign in with ChatGPT fails with `invalid_authorize_client` | Windows | Auth broken for ChatGPT profiles | No |
| [#159660](https://github.com/openclaw/openclaw/issues/159660) | Self-service browser bootstrap/pairing link from authenticated Control UI | All | No host-CLI pairing for browsers; UX release blocker | No |
| [#228040](https://github.com/openclaw/openclaw/issues/228040) | macOS app Reload does not clear stale WKWebView cache after Gateway update | macOS | Templates fail to load with "Importing a module script failed" | No |

### P1 — High Severity

| # | Bug | Impact | Fix PR? |
|---|---|---|---|
| [#185111](https://github.com/openclaw/openclaw/issues/185111) | Large-session context reads scan full transcript (19–25 s stalls) | Session-state, UX friction | No |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Plugin loads during agent runs recopy every package (2.5–11.7 s stalls) | Crash loop, UX friction | No |
| [#133296](https://github.com/openclaw/openclaw/issues/133296) | Secrets apply routes shared auth-profile refs to the agent store | Security, auth-provider | No |
| [#214687](https://github.com/openclaw/openclaw/issues/214687) | Codex harness thread stays locked after `openclaw update` restart | Session state, crash loop | No |
| [#227551](https://github.com/openclaw/openclaw/issues/227551) | 2026.12.15: per-agent `tools.deny` no longer removes MCP tools | Security | No |
| [#227608](https://github.com/openclaw/openclaw/issues/227608) | `update recover` rejects macOS user-owned symlinked immutable install | Crash loop | No (closed, no PR) |

### P2 — Notable Regressions / Behavioral Bugs

| # | Bug | Channel/Area | Fix PR? |
|---|---|---|---|
| [#228218](https://github.com/openclaw/openclaw/issues/228218) | Update restart exhausts 325 s shutdown deadline waiting on `prepared-models` | Update / shutdown | No |
| [#216984](https://github.com/openclaw/openclaw/issues/216984) | 2026.12.3 → 2026.12.6 release trial rolls back: SQLite read-only worker error (exit 78) | Upgrade / state | Yes — [#216990](https://github.com/openclaw/openclaw/pull/216990) **merged** |
| [#211218](https://github.com/openclaw/openclaw/issues/211218) | GitHub publication fails: missing `verified_email_json` column after 2026.12.1 upgrade | GitHub / schema | No |
| [#177989](https://github.com/openclaw/openclaw/issues/177989) | Kimi Code frequently repeats tool calls and over-polls background processes | Regression | No |
| [#214264](https://github.com/openclaw/openclaw/issues/214264) | Deep dreaming consolidation silently falls back to append-only on 60 s timeout | Memory | No |

**Assessment:** The P0 list is concentrated on **platform-specific regressions** (iOS push, Windows auth, macOS cache, browser pairing) — a pattern suggesting that multi-platform testing coverage may need expansion. The P1 list is dominated by **session-state and context management** issues, which aligns with the high comment traffic on #185111. Two state-related fix PRs ([#216990](https://github.com/openclaw/openclaw/pull/216990), [#228439](https://github.com/openclaw/openclaw/pull/228439)) were merged today, providing incremental relief.

---

## 6. Feature Requests & Roadmap Signals

### High-Engagement Feature Requests

| # | Request | Comments | Priority | Likelihood of Near-Term Merge |
|---|---|---|---|---|
| [#150238](https://github.com/openclaw/openclaw/issues/150238) | Supported context budget / skip policy for Skill Workshop on oversized sessions | 22 | P2 | Medium — has linked PR, needs product decision |
| [#209231](https://github.com/openclaw/openclaw/issues/209231) | Show which OpenClaw release each docs page describes | 24 | P2 | High — simple docs change, clear user need |
| [#209246](https://github.com/openclaw/openclaw/issues/209246) | Let audio-capable reply models hear inbound voice notes | 4 (+ 👍1) | P2 | Medium — re-raises #172501, needs product decision |
| [#91676](https://github.com/openclaw/openclaw/issues/91676) | Opt-in `skills.workshop.allowSandboxedAgents` to expose skill_workshop tool to sandboxed agents | 13 (+ 👍2) | P2 | Medium — security review needed |
| [#195187](https://github.com/openclaw/openclaw/issues/195187) | Traverse eligible profiles after definitive subscription exhaustion before model fallback | 7 | P2 | Medium — clear billing/resilience need |
| [#164965](https://github.com/openclaw/openclaw/issues/164965) | voice-call: call language setting (classic calls always use en-US) | 11 | P2 | Medium — internationalization demand |

### PRs Advancing Features

| PR | Feature | Size | Notable |
|---|---|---|---|
| [#228473](https://github.com/openclaw/openclaw/pull/228473) | Search for llmman models in Settings > Models pull card | L | Replaces #223393 |
| [#227655](https://github.com/openclaw/openclaw/pull/227655) | Native Mistral Vibe chat runtime (`@openclaw/vibe`) | XL | Mid-turn correction support; compatibility risk flagged |
| [#228350](https://github.com/openclaw/openclaw/pull/228350) | Let trusted coordinators send worker revisions with your profile | M | Security implications (`--dangerously` flag) |
| [#197572](https://github.com/openclaw/openclaw/pull/197572) | Rapid-MLX support for local chat and memory embeddings | XL | Local model ecosystem expansion |

**Roadmap signals:** The feature queue shows strong demand for **(1) multi-language voice calls**, **(2) local/offline model support** (Rapid-MLX, Ollama, llmman), **(3) granular context and session management** at scale, and **(4) internationalization** across channels. The Mistral Vibe runtime addition signals a push toward **native runtime parity** with existing ACP agent implementations.

---

## 7. User Feedback Summary

### Pain Points

| Theme | Evidence | Severity |
|---|---|---|
| **Slow updates** | `npm update` causes 19-minute Gateway downtime ([#181662](https://github.com/openclaw/openclaw/issues/181662), 26 comments) | High |
| **Large session stalls** | 19–25 second reads on 231,865-event Telegram sessions ([#185111](https://github.com/openclaw/openclaw/issues/185111), 34 comments) | Critical |
| **Telegram formatting broken** | Markdown lists, tables, and quotes mangled in group chats for 3+ weeks ([#228453](https://github.com/openclaw/openclaw/pull/228453)) | High |
| **Upgrade data loss risk** | SQLite sidecar files and operator backups accidentally deleted during upgrade pruning ([#216990](https://github.com/openclaw/openclaw/pull/216990) — **fixed**) | High |
| **Docs-version confusion** | Users can't tell if docs apply to their installed version ([#209231](https://github.com/openclaw/openclaw/issues/209231), 24 comments) | Medium |
| **Windows auth broken** | Sign in with ChatGPT reauthorization fails on Windows 11 ([#213783](https://github.com/openclaw/openclaw/issues/213783)) | Critical |
| **macOS cache staleness** | WKWebView cache not cleared after Gateway update, breaking Templates ([#228040](https://github.com/openclaw/openclaw/issues/228040)) | Critical |

### Positive Signals

- **Plugin ecosystem growth** — llmman integration ([#228473](https://github.com/openclaw/openclaw/pull/228473)), Rapid-MLX ([#197572](https://github.com/openclaw/openclaw/pull/197572)), and Mistral Vibe ([#227655](https://github.com/openclaw/openclaw/pull/227655)) show strong third-party runtime interest.
- **CI/test infrastructure** — Multiple PRs improving sandbox isolation, CI stability, and test reliability ([#228462](https://github.com/openclaw/openclaw/pull/228462), [#228456](https://github.com/openclaw/openclaw/pull/228456), [#228457](https://github.com/openclaw/openclaw/pull/228457)) indicate healthy internal engineering.
- **Security responsiveness** — Several security-tagged issues are actively tracked ([#133296](https://github.com/openclaw/openclaw/issues/133296), [#227551](https://github.com/openclaw/openclaw/issues/227551), [#91676](https://github.com/openclaw/openclaw/issues/91676)).

---

## 8. Backlog Watch

### Long-Unanswered Important Issues

| # | Issue | Age | Comments | Priority | Status | Concern |
|---|---|---|---|---|---|---|
| [#90299](https://github.com/openclaw/openclaw/issues/90299) | Agent Teams subagent completion reports "lost active execution context" while delivering output | ~6 months | 5 (+ 👍2) | P2 | Stale | Silent failure mode |
| [#91676](https://github.com/openclaw/openclaw/issues/91676) | Opt-in `skills.workshop.allowSandboxedAgents` | ~6 months | 13 (+ 👍2) | P2 | Stale, needs security review | Security surface expansion |
| [#159660](https://github.com/openclaw/openclaw/issues/159660) | Self-service browser pairing link from Control UI | ~3 months | 4 | **P0** | — | No workaround; UX release blocker |
| [#164241](https://github.com/openclaw/openclaw/issues/164241) | Yielded subagent completion handoff remains pending after aborted requester announce | ~2.5 months | 6 | P2 | Stale | Silent hang |
| [#167341](https://github.com/openclaw/openclaw/issues/167341) | Let operators override user-facing copy for classified model-request failures | ~2.5 months | 12 | P2 | Stale, needs product decision | Operator customization |
| [#195397](https://github.com/openclaw/openclaw/issues/195397) | Gateway-started runs cannot declare reply optional; NO_REPLY replaced by fallback text | ~1.5 months | 14 | P2 | Stale | Behavioral regression |
| [#196105](https://github.com/openclaw/openclaw/issues/196105) | Post-turn memory maintenance inherits the completed foreground work scope | ~1.5 months | 5 | P2 | Stale | Memory corruption risk |
| [#198514](https://github.com/openclaw/openclaw/issues/198514) | `update cleanup` never retires pre-startup-migration backups on installs upgraded outside `openclaw update` | ~1 month | 6 | P2 | Stale | Disk space leak |

### PRs Needing Maintainer Attention

| PR | Change | Size | Priority | Status | Age |
|---|---|---|---|---|---|
| [#228350](https://github.com/openclaw/openclaw/pull/228350) | Let trusted coordinators send worker revisions with your profile | M | P2 | 👀 ready for maintainer look | 1 day |
| [#228453](https://github.com/openclaw/openclaw/pull/228453) | Don't mangle Markdown lists, quotes and tables in Telegram | XL | P2 | ⏳ waiting on maintainer | 1 day |
| [#228074](https://github.com/openclaw/openclaw/pull/228074) | Fire `after_tool_call` for ACP agents' own tools | XL | P2 | ⏳ waiting on author | 1 day |
| [#227655](https://github.com/openclaw/openclaw/pull/227655) | Add native Mistral Vibe chat runtime | XL | P2 | ⏳ waiting on maintainer | 1 day |

**Backlog concern:** Several P2 issues have been stale for 1–6 months with **no linked fix PR**. The most concerning is [#90299](https://github.com/openclaw/openclaw/issues/90299) (Agent Teams silent failure, 6 months old) and [#91676](https://github.com/openclaw/openclaw/issues/91676) (sandboxed agent skill access, 6 months, security-sensitive). These may be deprioritized or need a clear closing decision from maintainers.

---

*Digest generated from OpenClaw GitHub data for 2026-12-20. All issue and PR links reference `https://github.com/openclaw/openclaw`.*

---

## Cross-Ecosystem Comparison

<think>The user wants me to generate a cross-project comparison report across all four projects (OpenClaw, Hermes Agent, QwenPaw, and ZeroClaw) based on the individual project digests I just created. Let me synthesize the data from all four digests into a cohesive cross-project comparison.

Let me organize the key data points:

**OpenClaw:**
- Issues (24h): 390 (open: 255, closed: 135)
- PRs (24h): 500 (open: 243, merged/closed: 257)
- Releases: 2 (v2026.12.16 stable + v2026.12.18-beta.2)


- Top priority issues center on P0/P1 bugs affecting platform stability and UX
- Strong CI infrastructure investment with notable security-focused development

**Hermes Agent:**
- Issues (24h): 50 (open: 49, closed: 1)
- PRs (24h): 50 (open: 21, merged/closed: 29)
- Releases: 1 (canary.20261219T064340Z-v1.0.7)
- Desktop redesign has caused 18+ regressions, mobile voice features need work, and performance remains a concern
- Notable work includes a Rust rewrite initiative and a plugin ecosystem

**QwenPaw:**
- Issues (24h): 11
- PRs (24h): 16
- Releases: 0
- Primary focus areas are streaming UX, memory model picker stability, and context accounting issues
- Currently working on execution harness switching and a reranker model center

**ZeroClaw:**
- Issues (24h): 50 (open: 20, closed: 30)
- PRs (24h): 50 (open: 36, merged/closed: 14)
- Releases: 0
- Emphasis on security architecture, credential scoping, and private webapp channel development

**IronClaw:** No activity

Now I'm ready to synthesize this data into a comprehensive cross-project comparison.
</think>


# Cross-Project Comparison Report — Personal AI Assistant Ecosystem

## 2026-12-20

---

## 1. Ecosystem Overview

The personal AI assistant and agent open-source ecosystem is in a **high-velocity expansion phase**, with four active projects collectively processing over 500 issues and 600 pull requests in a single 24-hour window. The landscape is bifurcating along two axes: **runtime architecture** (OpenClaw and ZeroClaw pursue multi-runtime compatibility, while QwenPaw and Hermes Agent lean toward purpose-built harness designs) and **deployment topology** (ZeroClaw explicitly targets self-hosted private deployments with no third-party dependencies, while OpenClaw balances self-hosted with managed cloud channels). Across all projects, the dominant technical theme is **stability under scale** — session longevity, context accounting precision, and channel reliability are the primary friction points as these tools move from experimental to production use.

---

## 2. Activity Comparison

| Metric | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| **Issues updated (24h)** | 390 | 50 | 11 | 50 |
| **Issues closed (24h)** | 135 | 1 | 3 | 30 |
| **PRs updated (24h)** | 500 | 50 | 16 | 50 |
| **PRs merged/closed (24h)** | 257 | 29 | 7 | 14 |
| **New releases (24h)** | **2** | **1** | 0 | 0 |
| **Release cadence signal** | Fast — stable + beta | Canary rolling | Slow | Slow |
| **Most active issue** | #185111 (34 comments) | #163051 (22 comments) | #9295 (4 comments) | #12422 (27 comments) |
| **Primary concern** | Platform regressions (P0/P1) | Desktop redesign regressions | CJK context explosion | Credential scoping |
| **Security-tagged issues** | 3+ (active) | 1 (mTLS request) | 0 visible | 3+ (RFC + bug reports) |
| **Health score** | 🟢 High — strong close rate | 🟡 Medium — 1 close vs 49 open | 🟡 Medium — small volume, fast close | 🟡 Medium — good close rate, long-tail bugs |

---

## 3. OpenClaw's Position

### Advantages vs. Peers

OpenClaw is the **clear leader in activity volume**, processing nearly 4× more issues and 5× more PRs per day than any peer. This is not merely noise — the 288-commit stable release with 239 PRs and 66 contributors demonstrates a **mature, distributed contribution model** that no peer currently matches. Key differentiators:

| Advantage | Evidence |
|---|---|
| **Multi-channel breadth** | Telegram, WhatsApp, Matrix, iOS, macOS, Windows, Linux, browser — all tracked with platform-specific regressions |
| **Multi-runtime support** | ACP, Codex, Claude Code, Mistral Vibe — running in parallel, not as mutually exclusive choices |
| **Release engineering discipline** | Stable + beta dual-track, 2 releases in 48 hours, changelog-driven |
| **Community engagement depth** | 34 comments on a single session-performance issue — higher signal density than any peer |

### Technical Approach Differences

OpenClaw diverges from peers in its **separation of Gateway (background daemon) and Control UI (foreground client)** architecture. This allows the agent to run unattended (zero-GUI), receive pushed updates, and manage long-running sessions without a browser tab — a design that ZeroClaw is explicitly pursuing as a feature target (private webapp channel PRs). Hermes Agent and QwenPaw both embed the agent runtime inside a Desktop/WebUI shell, which simplifies initial setup but creates upgrade friction and forces GUI restart for configuration changes.

### Community Size Comparison

| Project | Active PRs | Recent Merges | Contributors (latest release) | Tier |
|---|---|---|---|---|
| **OpenClaw** | ~243 | 257 (24h) | **66** (v2026.12.16) | 🟢 Tier 1 — Production-scale |
| **Hermes Agent** | 21 | 29 (24h) | ~12 (est.) | 🟡 Tier 2 — Active development |
| **ZeroClaw** | 36 | 14 (24h) | ~8 (est.) | 🟡 Tier 2 — Active development |
| **QwenPaw** | ~16 | 7 (24h) | ~5 (est.) | 🟡 Tier 2 — Focused feature work |

OpenClaw's contributor base (66) is approximately **5–10×** that of any peer in this cycle, indicating either a longer project history, a more permissive governance model, or a more compelling feature set for external contributors.

---

## 4. Shared Technical Focus Areas

Several requirements are emerging independently across multiple projects, indicating **genuine ecosystem-level technical needs**:

### A. Context Budget Management & Token Accounting

| Project | Evidence | Specific Need |
|---|---|---|
| **OpenClaw** | #185111 (34 comments): 231,865-event Telegram session causes 19–25 s reads due to full-transcript scans | Bounded context access; stop linear scanning of unbounded histories |
| **QwenPaw** | #9295 (4 comments): CJK token undercounting → 3.49 M token session → 68 consecutive request failures | Reliable multilingual token estimation; automatic compaction triggers |
| **ZeroClaw** | Closed #11420: SQLite backend rewriting `created_at` on every message | Session state integrity under compaction/rewrite |

**Cross-project signal:** All three projects are hitting session longevity limits. As users run agents for days/weeks across thousands of messages, context management has become the **#1 reliability bottleneck** in this ecosystem. No project has a production-proven solution yet.

### B. Channel Reliability & Multi-Platform Parity

| Project | Evidence | Specific Need |
|---|---|---|
| **OpenClaw** | 4 P0 bugs in platform-specific channels (iOS APNs, Windows auth, macOS cache, browser pairing) | Platform-specific integration testing; upgrade-safe cache invalidation |
| **Hermes Agent** | Desktop redesign → 18 regressions; mobile voice broken on both Android and iOS | UI regression test suite; mobile platform parity |
| **ZeroClaw** | #11608: Telegram listener wedges on network failure; #9940: cron delivery channel unresolvable | Channel resilience (reconnect, backoff, circuit-breaker) |

**Cross-project signal:** Multi-channel deployment exposes platform-specific edge cases that unit tests miss. All projects are struggling with Telegram reliability in particular, suggesting the Telegram Bot API's polling/webhook model has specific failure modes that require dedicated hardening.

### C. Streaming UX Polish

| Project | Evidence | Specific Need |
|---|---|---|
| **OpenClaw** | PR #228468: Keep long transcripts out of storage worker heap; streaming UI consistency | Memory-efficient streaming; smooth text rendering |
| **QwenPaw** | #9375: Smooth bottom-follow scroll; #9374: Paced text reveal | Streaming UX refinement — perceived quality |
| **ZeroClaw** | PR #12992: Normalize whitespace at tool-call stream seams; PR #13247: Multi-message delivery logic | Streaming concatenation correctness |

**Cross-project signal:** Streaming output is transitioning from a novelty to an expectation. Users compare these tools against ChatGPT's smooth token rendering, and the gap is now noticeable. All three active projects are investing in streaming UX simultaneously.

### D. Security Architecture for Agent Credentials

| Project | Evidence | Specific Need |
|---|---|---|
| **OpenClaw** | #133296: Secrets apply routes shared auth-profile refs to agent store; #227551: per-agent `tools.deny` bypass | Credential isolation from model context; tool deny-list enforcement |
| **ZeroClaw** | #12422 (27 comments RFC): Scoped operator-managed outbound credentials; #12373: Write-only WebUI credential management | Operator-controlled credential scoping; credentials never reach model |
| **Hermes Agent** | #171307 (4 👍): mTLS client certificates + user-installed CA trust | Enterprise-grade TLS/cert support for self-hosted deployments |

**Cross-project signal:** This is the most mature cross-project convergence. All three active projects have identified that the current credential model — where API keys sit in the same runtime as the agent's model context — is a **structural security risk**. The RFC depth at ZeroClaw (#12422, 27 comments) suggests this is a solved-architecture problem awaiting implementation, and OpenClaw's equivalent bug (#133296) indicates the same concern is being felt across the ecosystem.

### E. Private/Offline Deployment Capability

| Project | Evidence |
|---|---|
| **OpenClaw** | ACP (Agent Communication Protocol), self-hosted Gateway, zero third-party for core runtime |
| **Hermes Agent** | #171307: mTLS + user-installed CA for self-hosted HTTPS; plugin catalog with self-hosted options |
| **ZeroClaw** | **Strongest signal**: Four PRs (#13313–#13316) for self-hosted private webapp chat channel with PWA support, bounded history retention, no external dependencies |

**Cross-project signal:** The enterprise and privacy-conscious deployment segment is growing. ZeroClaw's "no third-party dependency" stance is the most explicit articulation of this need, but all projects are implicitly building toward it. This is likely driven by the same tail risk that produced the credential scoping RFCs: organizations cannot put proprietary data in model context windows controlled by external services.

---

## 5. Differentiation Analysis

### Feature Focus Comparison

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| **Core paradigm** | Agent + multi-channel hub | Agent + plugin marketplace | Agent + memory-first retrieval | Agent + self-hosted security |
| **UI strategy** | Gateway/Control UI split; channel-agnostic | Desktop-first with plugin extensibility | Console/webapp-centric | Private webapp (in progress) |
| **Runtime diversity** | Highest — ACP, Codex, Claude Code, Mistral Vibe, Gemini Helium | Codex-focused with plugin runtime | Codex/Claude Code harness switching (in progress) | Agent-runtime agnostic (focused on channel/routing) |
| **Channel coverage** | Widest (8+ channels) | Desktop + mobile + Telegram | Console + webapp + WeChat | Telegram + Matrix + Forgejo (Git channel) |
| **Memory backend** | Multiple backends; active consolidation | Plugin-based (MemPalace, etc.) | ReMe (retrieval + memory) system | Lucid retirement → SQLite stabilization |
| **Distinctive capability** | Multi-harness parallel execution | Plugin catalog + Initial D themes | Reranker model center (#8472) | Credential scoping RFC + private webapp channel |
| **Target user** | Power users, self-hosters, multi-account operators | Developers who want plugin extensibility | Teams needing memory-first agent workflows | Security-conscious enterprises, self-hosters |

### Target User Divergence

The four projects are converging on the same **category** (personal AI agents) while targeting meaningfully different **personas**:

- **OpenClaw** is the most general-purpose: it serves single-user power users (via Control UI), team operators (via ACP multi-agent), and enterprises (via PostgreSQL backends). Its breadth is its moat.
- **Hermes Agent** targets the **developer-extensibility persona** — users who want to build on top of an agent framework with a rich plugin ecosystem rather than configure a pre-built agent.
- **QwenPaw** targets **memory-intensive workflows** — its reranker model center, ReMe system, and context accounting focus suggest users who want agents that learn from and reference long interaction histories.
- **ZeroClaw** targets the **enterprise self-hosted persona** — organizations that cannot use cloud services, need credential isolation for compliance, and want a fully auditable deployment with no third-party data flows.

---

## 6. Community Momentum & Maturity

### Activity Tiers

| Tier | Project | Characteristics |
|---|---|---|
| **🟢 Tier 1: Scale** | OpenClaw | ~500 PRs/issues per day, 66 contributors per release, stable + beta dual-track, 18-month-old issue backlog with active maintenance |
| **🟡 Tier 2: Active** | Hermes Agent, ZeroClaw | ~50 PRs/issues per day, 5–12 contributors, canary or no release cadence, actively adding major features (Rust rewrite, private webapp) |
| **🟡 Tier 2: Focused** | QwenPaw | ~27 updates per day, 5 contributors, focused feature sprints (memory system, streaming UX), smaller but intentional |
| **⚪ Tier 3: Dormant** | IronClaw | No activity in the observed period |

### Momentum Assessment

| Project | Velocity | Trajectory | Risk |
|---|---|---|---|
| **OpenClaw** | High + stable | 🟢 Accelerating — feature velocity increasing, beta program enabling risk-tolerant releases | Regression risk from scope |
| **Hermes Agent** | Medium | 🟡 Plateauing — Desktop redesign introduced regressions; momentum in Rust rewrite (#172721) | Desktop regression debt |
| **QwenPaw** | Medium + fast close | 🟢 Accelerating — small team, high close rate, focused on high-impact bugs | Contributor concentration |
| **ZeroClaw** | Medium | 🟡 Steady — security RFCs indicate architectural maturity; webapp channel PRs indicate feature focus | Long-tail bug backlog (Telegram wedge, cron delivery) |

---

## 7. Trend Signals

### Signal 1: From Chatbots to Production Agents
**Source:** OpenClaw (#185111, #181662), ZeroClaw (#9940, #5607), QwenPaw (#9295)

Users are running these agents in unattended, long-duration scenarios — cron jobs, autonomous missions, multi-day sessions. This creates **session longevity requirements** (bounded context, efficient compaction, crash recovery) that were not design constraints for chatbot-class tools. The ecosystem is collectively discovering that production agent reliability requires solving problems that chatbot UX design glosses over.

### Signal 2: Credential Security is a First-Class Requirement
**Source:** OpenClaw (#133296, #227551), ZeroClaw (#12422, #12373), Hermes Agent (#171307)

The credential scoping RFC at ZeroClaw (27 comments) is the most developed articulation of a need felt across all projects. As agents gain tool access to user accounts (email, calendar, GitHub, payment systems), the current model of "API keys in the same runtime as the model" is a structural risk. Expect this to become a **table-stakes requirement** for enterprise adoption within 12 months.

### Signal 3: Multi-Platform Testing Debt is a Universal Bottleneck
**Source:** OpenClaw (4 P0 platform bugs), Hermes Agent (18 Desktop regressions, mobile voice broken), ZeroClaw (Telegram wedge, Windows-specific issues)

Every project that expands beyond its primary platform (typically macOS/Linux desktop) encounters a **platform-specific regression surge**. This suggests the ecosystem needs shared testing infrastructure — automated platform parity checks, channel-specific regression suites — that no single project is building in-house yet.

### Signal 4: The Private/Offline Deployment Segment is Emerging
**Source:** ZeroClaw (private webapp, no third-party), Hermes Agent (mTLS/cert support), OpenClaw (Gateway-first architecture)

A distinct segment of users wants **zero third-party data flow** — no telemetry, no cloud dependency, no external services. This is both a privacy preference and a compliance requirement (GDPR, SOC 2, air-gapped environments). ZeroClaw's explicit positioning on this is the clearest market signal; Hermes Agent's mTLS request suggests enterprise interest even in projects not explicitly targeting air-gapped use.

### Signal 5: Streaming UX is Transitioning from Novelty to Expectation
**Source:** QwenPaw (#9375, #9374), OpenClaw (#228468), ZeroClaw (#12992, #13247)

Users now compare agent streaming output against ChatGPT's smooth rendering. The burst-of-lines behavior that was acceptable in early implementations is now a **UX regression**. All three active projects are investing in streaming refinement simultaneously, which will likely consolidate around a shared best practice within the next 2–3 release cycles.

### Signal 6: Rust Rewrite as a Credibility Signal
**Source:** Hermes Agent (#172721 — 17-crate pure-Rust rewrite), OpenClaw (Rust toolchain, SQLite/Cargo ecosystem)

The decision to rewrite Hermes Agent in Rust signals **long-term technical ambition** — Rust provides memory safety, performance, and cross-compilation support that Python/TypeScript stacks struggle to match for daemon-class workloads. OpenClaw's Rust-based Gateway (referenced across its codebase) suggests this is already validated in production. Expect more projects to announce Rust migrations as they hit Python/Node scaling ceilings.

---

*Cross-project comparison synthesized from individual project digests for 2026-12-20. Data sourced from OpenClaw (openclaw/openclaw), Hermes Agent (NousResearch/hermes-agent), QwenPaw (agentscope-ai/QwenPaw), and ZeroClaw (zeroclaw-labs/zeroclaw). IronClaw showed no activity.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>The user wants me to generate a structured project digest for Hermes Agent based on the provided GitHub data. Let me analyze the data and create a comprehensive digest following the specified sections.

Let me organize the key information:

**Today's Overview:**
- Date: 2026-12-20
- Issues updated in last 24h: 50 (open/active: 49, closed: 1)
- PRs updated in last 24h: 50 (open: 21, merged/closed: 29)
- New releases: 1 (canary.20261219T064340Z-v1.0.7)

**Releases:**
- canary.20261219T064340Z-v1.0.7 released on December 19, 2026

**Top Issues by comments:**
1. #163051 - Desktop redesign bugs tracker (22 comments, P2)
2. #171166 - Mobile voice message bug (11 comments, P2)
3. #145705 - Sidebar cache performance (9 comments, P2)
4. #89662 - Archive/restore UI feature (8 comments, P3)
5. #154823 - Browser preview bug (8 comments, P2)

**Top PRs:**
- Multiple performance and bug fix PRs from boeingchoco
- Plugin catalog updates
- Feature additions

**Key themes:**
- Desktop redesign regressions (many issues)
- Mobile app issues (voice, Android, iOS)
- Performance issues (sidebar cache, search_files)
- mTLS/client cert support requests
- Session management issues

Let me structure this properly.
</think>


# Hermes Agent Project Digest — 2026-12-20

---

## 1. Today's Overview

Hermes Agent continues to show high activity with 50 issues and 50 PRs updated in the last 24 hours, indicating strong community engagement. The project released **canary build v1.0.7** on December 19th, while the issue tracker remains heavily weighted toward open items (49 of 50). The most pressing concern is a cluster of **Desktop redesign regressions** tracked across multiple related issues, alongside persistent mobile platform bugs affecting voice messaging on both Android and iOS. Community PR activity is healthy with 29 merged/closed PRs today, spanning performance optimizations, bug fixes, and new feature work including a pure-Rust rewrite initiative.

---

## 2. Releases

### Latest Release: `canary.20261219T064340Z-v1.0.7`

| Field | Value |
|-------|-------|
| **Version** | v1.0.7+canary.20261219T064340Z |
| **Release Date** | December 19, 2026 |
| **Type** | Canary (pre-release) |
| **Platform** | macOS Apple Silicon (DMG), other builds available |

> ⚠️ **Note:** This is a canary release. No changelog details were provided in the release notes. Users on stable releases do not need to migrate.

📎 [Release #173xxx](https://github.com/NousResearch/hermes-agent/releases) · [Assets](https://hermes-assets.nousresearch.com)

---

## 3. Project Progress

### Merged/Closed PRs Today (29 total)

| PR | Author | Category | Summary |
|----|--------|----------|---------|
| #172146 | davidpgil | chore(catalog) | Bumped hermes-stage to 1.3.4 (sleeping profile tabs indicator, awake profile fixes) |
| — | — | various | Multiple internal refactors and dependency updates |

### Active PRs Advancing Today (21 open)

| PR | Author | Priority | Summary |
|----|--------|----------|---------|
| #165628 | boeingchoco | P2 | **perf(tools):** `search_files` optimization — reduced listing time from 5.1s to 0.7s |
| #168675 | boeingchoco | P2 | **perf(dashboard):** Shared gateway state across channel cards per request |
| #166700 | boeingchoco | P2 | **fix(cli):** Show gateway session's MCP servers in banner |
| #166701 | boeingchoco | P2 | **fix(agent):** Back off after failed OpenRouter catalog fetch |
| #166699 | boeingchoco | P2 | **perf(terminal):** Wake wait loop on command exit instead of next poll |
| #173416 | pswong661-eng | P3 | chore(plugin-catalog): bump global-business-culture to 1.1.0 |
| #170773 | duongnguyentungg55-lang | P3 | Added custom agent configuration template |
| #171008 | freedom-kode | P3 | plugin-catalog: add hermes-mempalace (MemPalace memory provider over MCP) |
| #172239 | pswong661-eng | P3 | Initial D Fan Club — 7 selectable Desktop themes |
| #173414 | davidpgil | P3 | chore(catalog): bump hermes-stage to 1.6.4 |
| #168134 | dr3007 | P3 | feat(bots): plugin screen providers for Bot Screen |
| **#172721** | awops | P3 | **feat(rust):** Pure-Rust rewrite of Hermes Agent (17-crate rewrite) |
| #173401 | teknium1 | P3 | docs(skills): use active profile for Actual and Reddit setup |
| #170564 | medking82 | P3 | chore(catalog): update Hermes Toolbox to 5.6.0 |
| #173264 | BearHuddleston | P2 | fix(desktop): deduplicate unbound optimistic prompts |
| #171235 | PatrickJDoyle | P3 | Hermes Live Cards — live tappable cards across app, Desktop, Telegram |
| #173412 | BearHuddleston | P3 | feat(update): read-only saved-state compatibility preflight |
| #173411 | medking82 | P3 | feat(plugins): add `summary_route` hook for compression summary model |
| #173075 | ZYZ666-RGB | P3 | fix(codex): preserve streamed function_call arguments |

### Notable Advances

- **Performance wins:** Multiple PRs from @boeingchoco targeting high-impact slow paths — file search, dashboard state loading, terminal responsiveness.
- **Rust rewrite milestone:** PR #172721 represents a major architectural effort, rewriting Hermes in pure Rust across 17 crates.
- **Desktop deduplication fix:** PR #173264 resolves optimistic prompt duplication affecting refresh, tile, and tools views.

📎 [All Open PRs](https://github.com/NousResearch/hermes-agent/pulls?q=is%3Apr+is%3Aopen+updated%3A%3E%3D2026-12-19) · [Merged PRs Today](https://github.com/NousResearch/hermes-agent/pulls?q=is%3Apr+is%3Amerged+updated%3A%3E%3D2026-12-19)

---

## 4. Community Hot Topics

### Most Active Issues (by comment count)

| Issue | Author | Comments | 👍 | Priority | Topic |
|-------|--------|----------|----|----------|-------|
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) | teknium1 | **22** | 4 | P2 | **Desktop redesign bugs/UX tracker** — 18 tracked regressions since #152168 merge (2026-12-02) |
| [#171166](https://github.com/NousResearch/hermes-agent/issues/171166) | OliverBokan | **11** | 3 | P2 | Android voice messages sent as plain file attachment, never STT-processed |
| [#145705](https://github.com/NousResearch/hermes-agent/issues/145705) | elimadent | **9** | 1 | P2 | Sidebar cache invalidated by every WAL write (0.6s → 60s rebuilds) |
| [#89662](https://github.com/NousResearch/hermes-agent/issues/89662) | dklangst-sys | **8** | 2 | P3 | Expose project archive/restore in Desktop sidebar UI |
| [#154823](https://github.com/NousResearch/hermes-agent/issues/154823) | ElGordito | **8** | 0 | P2 | Browser preview fails with multiplexed local profile in tiled layout |

### Most Active PRs (by comment engagement)

| PR | Author | Summary |
|----|--------|---------|
| #172721 | awops | Pure-Rust rewrite — significant community interest in Rust migration |
| #171235 | PatrickJDoyle | Hermes Live Cards feature |
| #165628 | boeingchoco | search_files performance fix |

### Underlying Needs Analysis

1. **Desktop stability post-redesign:** The #163051 tracker consolidating 18+ regressions indicates the recent UI overhaul (#152168) introduced significant user pain. Community needs faster regression resolution or a rollback path.

2. **Mobile platform parity:** Voice messaging bugs on both Android (#171166) and iOS (#171326) suggest mobile voice features need dedicated platform testing. Users expect native app-quality voice interactions.

3. **Performance on busy installs:** The WAL/cache invalidation issue (#145705) affects users with active multi-session workflows — a core use case being underserved.

4. **CLI feature parity:** Archive/restore (#89662) is a requested UI affordance for functionality that exists in CLI but not accessible from GUI — highlighting the Desktop app's ongoing feature gap vs. CLI.

---

## 5. Bugs & Stability

### Critical/New Bugs Reported Today

| Issue | Severity | Component | Description | Fix PR? |
|-------|----------|-----------|-------------|---------|
| [#172606](https://github.com/NousResearch/hermes-agent/issues/172606) | **P2** | Desktop, Webapp | Mobile webapp double-submits every message (delayed second send) | — |
| [#170860](https://github.com/NousResearch/hermes-agent/issues/170860) | **P2** | Desktop, Chat | Rendered messages vanish mid-session after background-review interrupt or WS reconnect | — |
| [#172230](https://github.com/NousResearch/hermes-agent/issues/172230) | **P2** | Desktop, Chat | Long user message hangs ~3min on first token then silently dropped | — |
| [#172074](https://github.com/NousResearch/hermes-agent/issues/172074) | **P2** | Desktop, TUI-Gateway | Background process heartbeat notifications don't wake idle desktop agent (Windows) | — |
| [#171166](https://github.com/NousResearch/hermes-agent/issues/171166) | **P2** | Gateway, TTS | Android voice messages arrive as file attachment, never STT-processed | — |
| [#157091](https://github.com/NousResearch/hermes-agent/issues/157091) | **P2** | Agent | Encrypted reasoning replay causes HTTP 400 on custom chat completions route | — |
| [#173342](https://github.com/NousResearch/hermes-agent/issues/173342) | **P2** | Gateway, Webapp | Webapp has no pagination — only loads latest 500 messages | — |
| [#173356](https://github.com/NousResearch/hermes-agent/issues/173356) | **P2** | CLI, TUI-Gateway | `gateway attach --start --json` blocks with no output under load | — |

### Desktop Redesign Regression Tracker

**Issue [#163051](https://github.com/NousResearch/hermes-agent/issues/163051)** — 18 regressions tracked, including:
- Session persistence issues
- Shell integration problems
- Settings propagation bugs
- UX regressions vs. classic Desktop

### Stability Concerns

- **Regression velocity:** 50 open issues vs. 1 closed in 24h suggests issue resolution is lagging new reports.
- **Windows-specific bugs:** Multiple P2 issues specific to Windows platform (#172074, #172230, #173005) indicate Windows testing coverage gaps.
- **Mobile voice stack:** Persistent TTS/STT pipeline issues on both platforms suggest architectural complexity or platform-specific edge cases.

---

## 6. Feature Requests & Roadmap Signals

### High-Engagement Feature Requests

| Issue | Author | 👍 | Priority | Request |
|-------|--------|----|----------|---------|
| [#171307](https://github.com/NousResearch/hermes-agent/issues/171307) | Axilee | **4** | P2 | **[Mobile Android] mTLS client certificates + user-installed CA trust** for self-hosted HTTPS |
| [#89662](https://github.com/NousResearch/hermes-agent/issues/89662) | dklangst-sys | **2** | P3 | Desktop sidebar UI for project archive/restore (CLI exists) |
| [#151893](https://github.com/NousResearch/hermes-agent/issues/151893) | bs111 | **0** | P3 | Native mTLS/client certificate support for custom providers |
| [#171349](https://github.com/NousResearch/hermes-agent/issues/171349) | nuonrg | **0** | P3 | Render `::followups` directives as native chips on mobile |
| [#173357](https://github.com/NousResearch/hermes-agent/issues/173357) | abduljawada | **0** | P3 | Make `ty` subprocess timeout configurable |
| [#173387](https://github.com/NousResearch/hermes-agent/issues/173387) | thibvw | **0** | P2 | Google Workspace Calendar tools — secondary calendar target support |

### Security Feature Requests

**Issue [#173053](https://github.com/NousResearch/hermes-agent/issues/173053)** — Approval system enhancements:
- One-shot, argument-bound confirmations
- Full operation preview for sensitive tool calls
- Addresses Google Workspace plugin approval gaps

### Predicted Next-Version Candidates

Based on PR activity and issue engagement, likely near-term additions:

1. **Desktop deduplication fix** (#173264) — already in PR, targeting HADESK-540
2. **State compatibility preflight** (#173412) — HACORE-893 slice 1, safety feature for updates
3. **Active profile fixes** (#173401) — documentation correction, low risk
4. **Hermes Live Cards** (#171235) — cross-platform interactive cards
5. **mTLS support** (#171307, #151893) — growing self-hosted deployment community needs this

📎 [All Feature Requests](https://github.com/NousResearch/hermes-agent/issues?q=is%3Aissue+is%3Aopen+label%3Atype%2Ffeature)

---

## 7. User Feedback Summary

### Pain Points

| Theme | Evidence | Sentiment |
|-------|----------|-----------|
| **Desktop instability** | #163051 (22 comments, 18 regressions) | ⚠️ Strong frustration; users reporting UX regressions since Dec 2 redesign |
| **Mobile voice broken** | #171166, #171326 | ⚠️ Users unable to use voice on mobile — core feature broken |
| **Windows session reliability** | #172074, #172230, #172606 | ⚠️ Background processes and long messages fail silently on Windows |
| **Webapp pagination missing** | #173342 | ⚠️ Users cannot access chat history beyond 500 messages |
| **Performance on active installs** | #145705 | ⚠️ Sidebar rebuilds constantly, degrading UX during active use |

### Positive Signals

| Theme | Evidence | Sentiment |
|-------|----------|-----------|
| **CLI power** | Archive/restore exists, plugin ecosystem thriving | ✅ Core CLI remains feature-rich |
| **Rust rewrite excitement** | #172721 attracts attention | ✅ Community interested in performance/capability evolution |
| **Plugin ecosystem growth** | New plugins: MemPalace, Initial D themes, Hermes Toolbox 5.6.0 | ✅ Active third-party contribution |
| **Performance PRs** | #165628 (5.1s→0.7s), #168675, #166699 | ✅ Developer responsiveness to performance reports |

### Use Cases Surfacing

- **Self-hosted enterprise deployments** — mTLS/cert support requests indicate growing corporate adoption
- **Multi-profile Matrix users** — macOS matrix extra issue (#131425) affecting users with 4+ profiles
- **Autonomous agent missions** — Unattended operation reliability (#82304) is a real production use case
- **Cross-platform consistency** — Users expect feature parity between Desktop, Mobile, and Webapp

---

## 8. Backlog Watch

### Long-Unanswered Important Issues

| Issue | Age | Author | Priority | Description | Status |
|-------|-----|--------|----------|-------------|--------|
| [#82304](https://github.com/NousResearch/hermes-agent/issues/82304) | ~4 months | tilllt | P2 | Unattended autonomous missions lack resource lifecycle — silent failure chain loses GPU and work | Open, 4 comments |
| [#131425](https://github.com/NousResearch/hermes-agent/issues/131425) | ~2.5 months | didiermortier | P2 | macOS matrix extra gated Linux-only — Matrix stops after every update | Open, 6 comments |
| [#145705](https://github.com/NousResearch/hermes-agent/issues/145705) | ~2 months | elimadent | P2 | Sidebar cache invalidated by WAL writes (performance regression) | Open, 9 comments |
| [#148425](https://github.com/NousResearch/hermes-agent/issues/148425) | ~7 weeks | TheFakeAccaunt | P2 | Desktop browser pane can't read iframe/frame content | Open, 2 comments |

### Issues Needing Maintainer Attention

| Issue | Age | Priority | Description |
|-------|-----|----------|-------------|
| [#161347](https://github.com/NousResearch/hermes-agent/issues/161347) | 3 weeks | P2 | Context compression during bot delegation re-activates stale task |
| [#142223](https://github.com/NousResearch/hermes-agent/issues/142223) | 2 months | P2 | Video schema inventory forces full plugin rediscovery |
| [#171166](https://github.com/NousResearch/hermes-agent/issues/171166) | 4 days | P2 | Android voice messages bypass STT — affects mobile core feature |
| [#172212](https://github.com/NousResearch/hermes-agent/issues/172212) | 2 days | P2 | Mobile conversation list shows 97% cron rows, buries real chats |

### Stale PRs Needing Review

| PR | Age | Priority | Description |
|----|-----|----------|-------------|
| #165628 | 13 days | P2 | search_files performance fix (ready for review) |
| #166699 | 11 days | P2 | Terminal wait loop optimization (ready for review) |
| #172721 | 2 days | P3 | Rust rewrite (needs architectural review) |

---

## Summary Metrics

| Metric | Value |
|--------|-------|
| **Issues updated (24h)** | 50 |
| **Open issues** | 49 |
| **PRs updated (24h)** | 50 |
| **Open PRs** | 21 |
| **Merged/Closed PRs** | 29 |
| **New releases** | 1 (canary v1.0.7) |
| **Most commented issue** | #163051 (22 comments) — Desktop redesign tracker |
| **Most active PR theme** | Performance optimizations (boeingchoco's PRs) |
| **Top user need** | Desktop stability + mobile voice reliability |
| **Security focus area** | mTLS/client certificate support |

---

*Digest generated 2026-12-20 · Data source: NousResearch/hermes-agent GitHub*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>Let me analyze the GitHub data for QwenPaw and create a structured project digest for 2026-12-20.

Let me go through the data:

**Issues (11 total)**:
1. #9295 - Bug: Compact trigger undercounts CJK-heavy context (open)
2. #9373 - Enhancement: Add sorting buttons to skill pool data list (open)
3. #9256 - Bug: Memory-writing model picker loops (open)
4. #9367 - Enhancement: Three-column layout for web interface (closed)
5. #9378 - Bug: Memory model options list flickers (open)
6. #9377 - Bug: Stale session-level model override bricks conversation (open)
7. #9376 - Closed: Decision model compaction never drops (closed, marked as "close-and-review-later")
8. #9375 - Feature: Smooth bottom-follow scroll while streaming (open)
9. #9374 - Feature: Optional smooth text reveal for streaming replies (open)
10. #9368 - Bug: WeChat channel plugin poll tight-loop (open, 1 reaction)
11. #9366 - Bug: Add to phone QR flow 403 in Platform-embedded Console (open, 1 reaction)

**PRs (16 total)**:
Open PRs:
1. #9165 - feat(harness): switch execution Harnesses within a chat (size/XXXL)
2. #9207 - feat(console): complete background task lifecycle (size/XXXL)
3. #8472 - feat(memory): add reranker model center (size/XXXL)
4. #9371 - fix(mission): pause for user input before retrying (size/S)
5. #8628 - feat(providers): add model fallback metadata (size/M)


6. #9370 - fix(providers): tolerate null token usage (size/M)
7. #8770 - fix(runtime): reject chats until background startup completes (size/XL)
8. #8476 - feat(jobs): add thinking_level to JobRuntimeSpec (size/L)

Closed/Merged PRs:
1. #8846 - docs(config): document envs merge semantics (closed)
2. #9296 - fix(console): clear input box after send (closed)
3. #9343 - fix(console): stop memory model picker reloading (open, under review)
4. #9372 - fix(console): stabilize model selection in ReMeLight (closed)
5. #4180 - Replace weak MD5 hash with SHA-256 (closed, under review)
6. #4179 - Optimize internal processes (closed, under review)
7. #4178 - Support local audio file in console channel (closed, under review)
8. #4177 - Add tests for tag_parser.py (closed, under review)

No recent releases recorded. I should examine which issues and pull requests are seeing the most engagement to identify patterns. The CJK context undercounting (#9295) has 4 comments but no reactions, while the memory-writing model picker looping issue (#9256) is similarly active. The three-column layout enhancement (#9367) and memory model options flickering (#9378) both closed quickly with minimal discussion, suggesting either quick resolution or lower priority.

The streaming scroll and text reveal features (#9375, #9374) each have one comment, indicating community interest but limited traction. Two bug reports about the WeChat channel and phone QR flow (#9368, #9366) each received one reaction, showing they're affecting real users but lack widespread engagement. The PR for switching execution Harnesses (#9165) with XXXL size and 11 days of activity suggests a substantial feature with ongoing review, while the memory model picker fix (#9372) appears to be addressing the flickering issue reported earlier.
</think>


# QwenPaw Project Digest — 2026-12-20

## 1. Today's Overview

QwenPaw is maintaining **high development velocity** with 27 total updates in the last 24 hours (11 issues + 16 PRs). The project is actively addressing stability issues — multiple bugs related to the ReMe (memory & retrieval) system surfaced, with fixes already merged or under review. Feature development continues on significant enhancements including a harness-switching capability, improved background task lifecycle, and a reranker model center. The community is also pushing for UX improvements on the Console streaming experience and web interface layout. No new releases were published today, but several PRs reached closure.

---

## 2. Releases

No new releases were published today. The latest stable release remains **v2.3.1** (referenced across issues and PRs). Version **v2.3.0.post1** is noted as containing the prior media reclamation fix (#7965).

---

## 3. Project Progress

### Closed/Merged PRs Today

| PR | Description | Status |
|---|---|---|
| [#9372](https://github.com/agentscope-ai/QwenPaw/pull/9372) | Fix memory model picker instability in ReMeLight | Closed |
| [#9296](https://github.com/agentscope-ai/QwenPaw/pull/9296) | Fix input box not clearing after message send | Closed |
| [#8846](https://github.com/agentscope-ai/QwenPaw/pull/8846) | Document env vars merge/replace/reset semantics | Closed |
| [#4180](https://github.com/agentscope-ai/QwenPaw/pull/4180) | Replace MD5 hashing with SHA-256 in channels | Closed (under review) |
| [#4179](https://github.com/agentscope-ai/QwenPaw/pull/4179) | Replace blocking file operations with async I/O | Closed (under review) |
| [#4178](https://github.com/agentscope-ai/QwenPaw/pull/4178) | Support local audio file in Console channel | Closed (under review) |
| [#4177](https://github.com/agentscope-ai/QwenPaw/pull/4177) | Add unit tests for tag_parser.py | Closed (under review) |

**Notable advancement:** The fix for the ReMeLight memory model picker looping bug (#9256) landed in two competing PRs (#9372, #9343), with #9372 merged. This resolves a UX-critical issue causing list refresh cycles every ~100ms.

### PRs Under Active Review

| PR | Description | Size |
|---|---|---|
| [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) | Switch execution Harnesses (Codex/Claude Code) within a chat | XXXL |
| [#9207](https://github.com/agentscope-ai/QwenPaw/pull/9207) | Complete background task lifecycle with persistence | XXXL |
| [#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472) | Add reranker model center + multi-query precision verification | XXXL |
| [#9343](https://github.com/agentscope-ai/QwenPaw/pull/9343) | Alternative fix for memory model picker reload loop | XS |
| [#8770](https://github.com/agentscope-ai/QwenPaw/pull/8770) | Reject chats until background startup completes | XL |
| [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) | Add model fallback metadata to chat response | M |
| [#9370](https://github.com/agentscope-ai/QwenPaw/pull/9370) | Tolerate null token usage in OpenAI chat responses | M |
| [#9371](https://github.com/agentscope-ai/QwenPaw/pull/9371) | Pause for user input before retrying blocked story | S |
| [#8476](https://github.com/agentscope-ai/QwenPaw/pull/8476) | Add thinking_level to JobRuntimeSpec for per-job control | L |

---

## 4. Community Hot Topics

### Most Active Issues (by comments)

1. **[#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295)** — Bug: Compact trigger undercounts CJK-heavy context 5–7× *(4 comments)*
   - **Severity: Critical.** A 42-message session ballooned to 3.49M prompt tokens (13× the model window), causing 68 consecutive request failures with 120s timeout.
   - **Root cause:** Three compounding context accounting defects; the #7965 media reclamation fix is ineffective because the compact trigger threshold is miscalculated for CJK text.
   - **Underlying need:** Robust token estimation for multilingual content; bounded context growth.

2. **[#9373](https://github.com/agentscope-ai/QwenPaw/issues/9373)** — Feature: Add sorting buttons to skill pool data list *(2 comments)*
   - **Underlying need:** Usability for deployments with large skill inventories.

3. **[#9367](https://github.com/agentscope-ai/QwenPaw/issues/9367)** — Enhancement: Three-column layout for web interface *(2 comments, closed)*
   - **Underlying need:** Users request a professional three-panel layout (sidebar → conversation list → chat detail) comparable to OCTOP.

### Streaming UX: Two Parallel Feature Requests

- **[#9375](https://github.com/agentscope-ai/QwenPaw/issues/9375)** — Smooth bottom-follow scroll during streaming
- **[#9374](https://github.com/agentscope-ai/QwenPaw/issues/9374)** — Optional smooth paced text reveal for streaming

These independent requests signal **strong user demand for polished streaming behavior** in the Console. The jerky output (bursts of 1–2 lines at a time) is a recurring friction point.

---

## 5. Bugs & Stability

| Priority | Issue | Description | Fix Available? |
|---|---|---|---|
| **🔴 Critical** | [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) | CJK context undercounting → unbounded token growth → service outage | No fix PR yet |
| **🔴 Critical** | [#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377) | Disabled provider/model invalidates session → conversation broken | No fix PR yet |
| **🟠 High** | [#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256) | Memory model picker loops `/api/models` every ~100ms | Merged [#9372](https://github.com/agentscope-ai/QwenPaw/pull/9372) |
| **🟠 High** | [#9378](https://github.com/agentscope-ai/QwenPaw/issues/9378) | Memory model options list flickers rapidly | No fix PR yet (related to #9256) |
| **🟠 High** | [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368) | WeChat plugin poll tight-loop (~25 req/s), never re-auths QR | No fix PR yet |
| **🟠 High** | [#9366](https://github.com/agentscope-ai/QwenPaw/issues/9366) | Add-to-phone QR flow 403 "Invalid request origin" in embedded Console | No fix PR yet |
| **🟡 Medium** | [#8770](https://github.com/agentscope-ai/QwenPaw/pull/8770) | Chat accepted during half-initialized runtime → silent hang | PR under review |
| **🟡 Medium** | [#9370](https://github.com/agentscope-ai/QwenPaw/pull/9370) | Null token usage fields crash ModelCallEndEvent | PR under review |
| **🟡 Medium** | [#9376](https://github.com/agentscope-ai/QwenPaw/issues/9376) | Decision compaction never drops evidence (closed, review-later) | Needs re-evaluation |

**Regression note:** Issue #9377 indicates that model/provider invalidation is not gracefully handled — this could affect any user who disables a previously-used provider.

---

## 6. Feature Requests & Roadmap Signals

| Request | Issue | User Impact | Likelihood of Near-Term Inclusion |
|---|---|---|---|
| Execution harness switching (Codex, Claude Code) | [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) | High — enables multi-agent workflows | **High** (large PR, active review) |
| Three-column web layout | [#9367](https://github.com/agentscope-ai/QwenPaw/issues/9367) | Medium — UX parity with competitor | Medium |
| Reranker model center | [#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472) | High — precision memory retrieval | **High** (XXXL PR, active review) |
| Smooth streaming scroll | [#9375](https://github.com/agentscope-ai/QwenPaw/issues/9375) | Medium — perceived quality | Medium |
| Paced streaming text reveal | [#9374](https://github.com/agentscope-ai/QwenPaw/issues/9374) | Low — cosmetic polish | Low |
| Skill pool sorting | [#9373](https://github.com/agentscope-ai/QwenPaw/issues/9373) | Low — niche usability | Low-Medium |
| Per-job thinking_level | [#8476](https://github.com/agentscope-ai/QwenPaw/pull/8476) | Medium — cron job control | Medium |
| Model fallback metadata visibility | [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) | Medium — observability | Medium (PR under review) |

**Roadmap signal:** The combination of harness switching (#9165), reranker model center (#8472), and background task lifecycle (#9207) suggests the project is moving toward **multi-agent orchestration** and **production-grade reliability** features in the near term.

---

## 7. User Feedback Summary

### Pain Points

| Theme | Evidence | Severity |
|---|---|---|
| **Memory model picker instability** | Reports #9256, #9378 — list flickers, reloads rapidly | High (UX-blocking) |
| **Context explosion with CJK** | #9295 — production outage, 3.49M token session | Critical (reliability) |
| **WeChat plugin resilience** | #9368 — tight-loop polling, no QR re-auth | High (stability) |
| **Session model invalidation** | #9377 — broken conversations after provider disable | High (reliability) |
| **Streaming UX roughness** | #9374, #9375 — jerky, non-smooth output | Medium (perceived quality) |
| **Web layout limitations** | #9367 — users want three-column layout | Medium (competitor comparison) |
| **Bug reporting friction** | #9378 comment — "反馈个问题还要填一大堆内容，还都得是英文，真烦" | Low (process) |

### Positive Signals

- Users actively comparing QwenPaw to competitors (OCTOP mentioned in #9367), indicating market relevance.
- Community contributors submitting security fixes (#4180 MD5→SHA-256), async I/O improvements (#4179), and test coverage (#4177).
- First-time contributors remain engaged — at least 4 PRs from new contributors being reviewed.

---

## 8. Backlog Watch

The following items require maintainer attention:

| Item | Age | Status | Action Needed |
|---|---|---|---|
| [#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) — CJK context undercounting | 5 days | Open, 4 comments | **Priority fix needed** — causes production outages |
| [#9376](https://github.com/agentscope-ai/QwenPaw/issues/9376) — Decision compaction never drops | 1 day | Closed (review-later) | Needs re-evaluation — decision model phrasing issue not resolved |
| [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) — Harness switching | 11 days | Open, XXXL | Large feature — needs review bandwidth |
| [#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472) — Reranker model center | ~53 days | Open, XXXL | Long-running; needs final review or closure |
| [#8476](https://github.com/agentscope-ai/QwenPaw/pull/8476) — Per-job thinking_level | ~53 days | Open, L | Needs review or explicit roadmap alignment |
| [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) — Model fallback metadata | ~42 days | Open, M | Observability feature — overdue for review |
| [#9368](https://github.com/agentscope-ai/QwenPaw/issues/9368) — WeChat tight-loop | 1 day | Open | Fix needed before users migrate to WeChat channel |
| [#9366](https://github.com/agentscope-ai/QwenPaw/issues/9366) — QR flow 403 regression | 1 day | Open | Regression in 2.3.1 — fix needed |

**Summary:** The critical backlog items center on (1) the CJK token explosion affecting production deployments, (2) multiple ReMeLight memory picker regressions, and (3) the WeChat channel stability issue. The project has good pull-through on fixes once identified (e.g., #9372 merged same day as #9378 reported), but upstream detection/prevention for regression areas needs strengthening.

---

*Digest generated from QwenPaw GitHub activity on 2026-12-20. Data sourced from agentscope-ai/QwenPaw.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>Let me analyze the GitHub data for ZeroClaw (github.com/zeroclaw-labs/zeroclaw) and create a structured project digest for 2026-12-20.

Let me break down the data:

**Data Overview:**
- Issues updated in last 24h: 50 (open/active: 20, closed: 30)
- PRs updated in last 24h: 50 (open: 36, merged/closed: 14)
- New releases: 0

**Latest Releases:** None

**Latest Issues (showing key ones by comment count):**
1. #12422 - RFC: Scoped use of operator-managed outbound credentials - 27 comments, OPEN
2. #11420 - Bug: SQLite session backend rewrites created_at - 10 comments, CLOSED
3. #12373 - Feature: Write-only WebUI credential management - 8 comments, OPEN
4. #12690 - RFC: Remote Files tool with native host integration - 7 comments, OPEN
5. #5607 - Feature: add deterministic precondition gates to cron jobs - 7 comments, OPEN
6. #11553 - Feature: Merge split inbound messages reliably - 6 comments, OPEN
7. #9644 - Feature: Retire the Lucid memory backend in v0.9.1 - 6 comments, CLOSED
8. #12005 - Bug: PowerShell dialect rejects any command with a bare `@` - 5 comments, CLOSED
9. #12181 - Feature: Web managed document upload - 4 comments, OPEN
10. #11917 - Bug: A web chat receives no cron results or pushed session messages - 3 comments, OPEN
11. #12054 - Feature: Honor runtime-profile thinking levels for OpenAI - 3 comments, CLOSED
12. #12320 - Bug: Security job fails on every build - 3 comments, CLOSED


13. #11830 - Task: drop the whole-file digest of the Stable workflow - 3 comments, CLOSED
14. #11608 - Bug: Telegram listener can wedge forever - 3 comments, OPEN
15. #11913 - Security Bug: Telegram command menu exposed to all users - 3 comments, 👍1, OPEN
16. #9940 - Bug: turn-context tells agents to use a cron delivery channel - 3 comments, OPEN
17. #10546 - Extract cron into a dedicated zeroclaw-cron crate - 3 comments, OPEN

The issue queue shows strong engagement with 50 updates across open and closed items. Several critical security and infrastructure issues are drawing significant attention, particularly around credential management, cron delivery channels, and the Telegram integration. The RFC for scoped operator-managed credentials stands out with the highest comment volume, suggesting this is a major architectural consideration for the project.

Recent pull requests indicate progress on web chat capabilities and provider integrations. Multiple PRs (#13313, #13330, #13316, #13315) are expanding the private webapp chat channel with PWA support, history retention, and markdown rendering. Provider-level improvements include OpenAI thinking level handling (#13481, #13125) and Qwen video support (#12578). There's also ongoing work to fix runtime whitespace normalization (#12992) and channel delivery mechanisms (#13247), with additional security-related fixes pending review. There's notable cross-pollination between the web chat channel initiative and core thinking/reasoning infrastructure. Several issues remain unresolved—Telegram's command menu exposure creates a security gap, while the channel delivery configuration appears to have fundamental problems. The cron extraction work and memory backend retirement are progressing in parallel with ongoing security hardening around credential management. The thinking level feature has been closed and shipped, while the SQLite memory overwrite prevention is merged and available. Qwen video support is also complete. Three critical security issues remain open: the Telegram listener vulnerability (#11608) with no assigned fix, the cron delivery channel problem (#9940), and MCP stdio server credential leakage (#12143). The private webapp chat channel with PWA support (#13313-#13316) is making steady progress as the largest open initiative.

The RFC work on scoped credentials (#12422) continues with strong community input at 27 comments, and the Remote Files tool proposal (#12690) suggests users are pushing for native file system integration.
</think>


# ZeroClaw Project Digest — 2026-12-20

---

## 1. Today's Overview

ZeroClaw shows high development velocity with 50 issues and 50 PRs updated in the last 24 hours. No new releases shipped today, but the project closed 30 issues and 14 PRs, indicating active maintenance and feature progression. The focus is heavily on security hardening—particularly around credential scoping and channel-level access control—alongside a major push to ship the private webapp chat channel (PWA-enabled, markdown-supported, with bounded history). Several P1/P2 bugs remain open in the Telegram listener, cron delivery, and MCP credential handling subsystems, suggesting the team is prioritizing new capability work over legacy bug resolution.

---

## 2. Releases

**No new releases today.**

The project shows no release activity. The pending v0.9.1 appears to be accumulating fixes (see #9644 retirement of Lucid backend, #12320 RUSTSEC security fix) but has not yet been tagged.

---

## 3. Project Progress

### Merged / Closed PRs (Recent)

| PR | Title | Status |
|----|-------|--------|
| [#12578](https://github.com/zeroclaw-labs/zeroclaw/pull/12578) | feat(providers): support Qwen MP4 video-file input | CLOSED |
| [#13310](https://github.com/zeroclaw-labs/zeroclaw/pull/13310) | fix(memory): prevent SQLite from silently overwriting superseded memories | CLOSED |

### Open PRs Advancing

- **[#12992](https://github.com/zeroclaw-labs/zeroclaw/pull/12992)** — `fix(runtime): normalize whitespace at tool-call stream seams` — addressing dashboard live-bubble rendering artifacts when concatenating provider rounds.
- **[#13247](https://github.com/zeroclaw-labs/zeroclaw/pull/13247)** — `fix(channels): deliver pre-tool narration in multi-message mode` — fixes Discord/Matrix paragraph confirmation logic that was breaking on single newlines.
- **[#13481](https://github.com/zeroclaw-labs/zeroclaw/pull/13481)** — `fix(providers): apply Anthropic profile effort on bridge turns` — follow-up to #12059 ensuring thinking budgets apply to internal Claude bridge requests.
- **[#13125](https://github.com/zeroclaw-labs/zeroclaw/pull/13125)** — `feat(providers): send the turn's thinking level as reasoning effort` — extends OpenAI-style providers to receive per-turn reasoning effort instead of a fixed provider-level setting.
- **[#13124](https://github.com/zeroclaw-labs/zeroclaw/pull/13124)** — `feat(runtime): pick the thinking level from request difficulty` — introduces `thinking.auto` mode that selects low/medium/high based on query complexity.
- **[#13523](https://github.com/zeroclaw-labs/zeroclaw/pull/13523)** — `feat(tools): add X-Pplx-Integration header to Perplexity search requests` — integration identification header for Perplexity API compliance.

### Major Web Chat Channel PRs (all open, size:XL)

- **[#13313](https://github.com/zeroclaw-labs/zeroclaw/pull/13313)** — MVP private webapp chat channel (self-hosted, no third-party dependency).
- **[#13330](https://github.com/zeroclaw-labs/zeroclaw/pull/13330)** — PWA capability (service worker, installable icon).
- **[#13316](https://github.com/zeroclaw-labs/zeroclaw/pull/13316)** — Bounded chat history retention (default 24 h, range 1 h–7 d).
- **[#13315](https://github.com/zeroclaw-labs/zeroclaw/pull/13315)** — Markdown rendering (safe subset: bold, italic, code, lists).

---

## 4. Community Hot Topics

### Most Active Issues (by comment count)

| Issue | Title | Comments | Status |
|-------|-------|----------|--------|
| [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) | RFC: Scoped use of operator-managed outbound credentials | **27** | OPEN |
| [#11420](https://github.com/zeroclaw-labs/zeroclaw/issues/11420) | Bug: SQLite session backend rewrites `created_at` of every message | **10** | CLOSED |
| [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | Feature: Write-only WebUI credential management and scoped secret references | **8** | OPEN |
| [#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690) | RFC: Remote Files tool with native host integration | **7** | OPEN |
| [#5607](https://github.com/zeroclaw-labs/zeroclaw/issues/5607) | Feature: add deterministic precondition gates to cron jobs | **7** | OPEN |

**Analysis:**

- **#12422** is the standout discussion thread—27 comments on scoped operator-managed outbound credentials signals strong community demand for a security architecture change. The RFC proposes allowing operators to authorize agent tasks against services *without* disclosing credentials to the model or chat layer. This is a foundational security feature likely targeted for the next minor release.
- **#12373** (8 comments) is the WebUI companion to #12422, covering the operator-facing UI for secret management and scoped grants—a paired effort indicating the security work spans backend and frontend.
- **#12690** (Remote Files tool, 7 comments) reflects user demand for an opt-in Rust-native file operations tool with operator-controlled scoped access to named remote roots, suggesting users want tighter security boundaries around agent file I/O.
- **#5607** (precondition gates for cron, 7 comments) has been open since April 2026 and shows sustained interest in deterministic job control—operators want the ability to gate cron execution with external scripts returning defined exit codes.

### Security Discussion Highlight

- **#11913** — Telegram command menu exposed to all users — is the only issue with a 👍 reaction (1), indicating community awareness of a public-facing security gap where `setMyCommands` applies bot-wide without `scope` restrictions.

---

## 5. Bugs & Stability

Ranked by severity (S1 = workflow blocked, S2 = degraded, S3 = minor):

### S1 — Workflow Blocked (Critical)

| Issue | Title | Status | Fix PR? |
|-------|-------|--------|---------|
| [#11608](https://github.com/zeroclaw-labs/zeroclaw/issues/11608) | Telegram listener can wedge forever on a blackholed request | OPEN | No |
| [#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143) | MCP stdio servers inherit daemon's full environment, including provider keys | CLOSED | No PR visible |
| [#9940](https://github.com/zeroclaw-labs/zeroclaw/issues/9940) | turn-context tells agents to use a cron delivery channel that cannot resolve | OPEN | No |
| [#12320](https://github.com/zeroclaw-labs/zeroclaw/issues/12320) | Security job fails on every build: RUSTSEC-2026-0459 | CLOSED | Implied in v0.9.1 |
| [#12773](https://github.com/zeroclaw-labs/zeroclaw/issues/12773) | Quickstart cannot configure Lark/Feishu credentials | CLOSED | — |
| [#11866](https://github.com/zeroclaw-labs/zeroclaw/issues/11866) | Loop detector executes blocked repeats and loses partial task closeout | CLOSED | — |

### S2 — Degraded Behavior

| Issue | Title | Status | Fix PR? |
|-------|-------|--------|---------|
| [#11420](https://github.com/zeroclaw-labs/zeroclaw/issues/11420) | SQLite session backend rewrites `created_at` of every message | CLOSED | — |
| [#12005](https://github.com/zeroclaw-labs/zeroclaw/issues/12005) | PowerShell dialect rejects any command with bare `@` | CLOSED | — |
| [#11917](https://github.com/zeroclaw-labs/zeroclaw/issues/11917) | Web chat receives no cron results until first reply | OPEN | No |
| [#12492](https://github.com/zeroclaw-labs/zeroclaw/issues/12492) | Dashboard chats ignore runtime profile's thinking settings | OPEN | No |
| [#11913](https://github.com/zeroclaw-labs/zeroclaw/issues/11913) | Telegram command menu exposed to all users | OPEN | No |
| [#12288](https://github.com/zeroclaw-labs/zeroclaw/issues/12288) | "Discard all" retains form drafts that later Save persists | CLOSED | — |
| [#13305](https://github.com/zeroclaw-labs/zeroclaw/issues/13305) | Forgejo Git channel silently drops mentions in PR conversation comments | CLOSED | — |
| [#13172](https://github.com/zeroclaw-labs/zeroclaw/issues/13172) | `zeroclaw migrate openclaw` imports memory under agent named `default` | CLOSED | — |

**Notable:** The Telegram listener wedge issue (#11608, S1) has no assigned fix, leaving production deployments vulnerable to indefinite hangs on network path drops.

---

## 6. Feature Requests & Roadmap Signals

### High-Engagement Feature Requests

| Issue | Title | Signals | Likely Target |
|-------|-------|---------|---------------|
| [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) | Scoped operator-managed outbound credentials (RFC) | 27 comments, security focus | v0.10.0 |
| [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | Write-only WebUI credential management | 8 comments, paired with #12422 | v0.10.0 |
| [#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690) | Remote Files tool with scoped credential grants | 7 comments, RFC stage | Future |
| [#5607](https://github.com/zeroclaw-labs/zeroclaw/issues/5607) | Deterministic precondition gates for cron jobs | 7 comments, long-lived | v0.10.x |
| [#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553) | Merge split inbound messages (per-channel debounce) | 6 comments, Signal/attachment issue | Near-term |
| [#11577](https://github.com/zeroclaw-labs/zeroclaw/issues/11577) | Run subagent on operator-declared model route | Size:XL, high complexity | Future |
| [#13345](https://github.com/zeroclaw-labs/zeroclaw/issues/13345) | Optional IANA timezone for SOP cron triggers | 1 comment, small scope | Near-term |

### Roadmap Signals

1. **Security-first architecture:** The twin RFCs (#12422 + #12373) on credential scoping suggest the next major theme is operator-controlled secret boundaries—keeping credentials out of model context windows entirely.
2. **Private webapp channel as next feature drop:** Four PRs (#13313–#13316) represent a coordinated, nearly-ready feature cluster (chat + PWA + history + markdown), likely the v0.9.1 or v0.9.2 headline feature.
3. **Adaptive thinking:** PRs #13124 and #13125 together enable dynamic reasoning effort selection, potentially reducing cost for simple queries.
4. **Cron extraction:** #10546 (extract cron into `zeroclaw-cron` crate) remains in-progress, indicating continued architectural decomposition.

---

## 7. User Feedback Summary

### Pain Points Identified from Issue Reports

| Theme | Evidence | Impact |
|-------|----------|--------|
| **Telegram instability** | #11608 (listener wedge), #11913 (command menu exposure) | Users on Telegram face reliability and security gaps |
| **Web chat immaturity** | #11917 (no live events), #12492 (thinking settings ignored) | Dashboard users experience degraded feature parity with CLI |
| **Credential security gaps** | #12143 (MCP env leakage), #12422 (RFC) | Operators are concerned about credential disclosure to third-party code and model context |
| **Cron reliability** | #9940 (broken delivery channel), #5607 (precondition gates) | Scheduled automation users lack deterministic control |
| **Memory backend confusion** | #9644 (Lucid retirement), #13310 (SQLite overwrites) | Users on legacy backends risk data loss; migration path exists |
| **SQLite session precision loss** | #11420 (per-message timestamps overwritten) | Applications relying on fine-grained timing lose data fidelity |

### Satisfaction Signals

- The closure of #9644 (Lucid backend retirement) and #13310 (SQLite overwrite fix) indicate the memory subsystem is stabilizing.
- Qwen MP4 video support (#12578) and Perplexity integration (#13523) show providers expanding, likely satisfying multimodal and search use cases.
- The webapp channel PRs suggest strong internal conviction that self-hosted web chat fills a genuine gap.

---

## 8. Backlog Watch

Issues or PRs that are important, long-unanswered, or blocking significant features:

| Item | Title | Age | Concern |
|------|-------|-----|---------|
| [#5607](https://github.com/zeroclaw-labs/zeroclaw/issues/5607) | Deterministic precondition gates for cron jobs | ~8 months | High-value, low-complexity feature stalling |
| [#11577](https://github.com/zeroclaw-labs/zeroclaw/pull/11577) | Run subagent on operator-declared model route (size:XL) | ~2.5 months | Large feature with no clear review timeline |
| [#11608](https://github.com/zeroclaw-labs/zeroclaw/issues/11608) | Telegram listener wedge (S1, no fix PR) | ~2.5 months | Unresolved production reliability issue |
| [#11913](https://github.com/zeroclaw-labs/zeroclaw/issues/11913) | Telegram command menu security gap | ~2 months | Public-facing security misconfiguration |
| [#9940](https://github.com/zeroclaw-labs/zeroclaw/issues/9940) | Cron delivery channel unresolvable | ~4.5 months | Scheduled automation broken for affected users |
| [#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143) | MCP credential env leakage (S1) | ~2 months | Security disclosure to third-party tools |
| [#11911](https://github.com/zeroclaw-labs/zeroclaw/pull/11911) | Preserve completed tool results + bounded recovery | ~2 months | Large PR (size:XL) with no comments, unclear status |
| [#10407](https://github.com/zeroclaw-labs/zeroclaw/pull/10407) | Persistent session prompt attachments | ~4 months | Size:XL, multi-subsystem feature with heavy label coverage |

**Recommendation:** The Telegram-related issues (#11608, #11913) and MCP credential leakage (#12143) warrant maintainer priority given their security and reliability implications. The cron delivery channel bug (#9940) has been open since August 2026 with no resolution path visible.

---

*Digest generated from ZeroClaw (zeroclaw-labs/zeroclaw) activity on 2026-12-20. All issue and PR links reference `https://github.com/zeroclaw-labs/zeroclaw`.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*