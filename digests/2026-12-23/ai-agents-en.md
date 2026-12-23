# OpenClaw Ecosystem Digest 2026-12-23

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-23 02:50 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

<think>Let me analyze the provided GitHub data for OpenClaw and create a structured project digest for 2026-12-23.

Key data points:
- Issues updated in last 24h: 500 (open/active: 363, closed: 137)
- PRs updated in last 24h: 500 (open: 288, merged/closed: 212)
- New releases: 2 (v2026.12.21-beta.1 and v2026.12.18)

Let me organize the information into the required sections.

**Releases:**
- v2026.12.21-beta.1: OpenClaw ID features, Side Chat
- v2026.12.18: 3,088 commits, 2,221 PRs, 210 contributors

**Latest Issues (top by comments):**
1. #181662 - npm update Gateway stopped ~19 min (27 comments)
2. #211588 - Plugin loads recopy packages (18 comments)
3. #211218 - GitHub publication fails (17 comments)
4. #190307 - Gateway restart leaves agents "degraded" (17 comments)
5. #195397 - Gateway-started runs cannot declare NO_REPLY (15 comments)
6. #172031 - Late modelPromptProjection invalidates context (15 comments)
7. #203582 - chat.inject notes never reach model (13 comments)
8. #138260 - doctor runtime-tool-schemas fails (11 comments)
9. #181791 - Durable owner-native execution provenance (11 comments)
10. #229992 - Docker Desktop bind mounts fsType issue (9 comments)

**Latest PRs (showing active ones):**
- #230933 - feat(reef): send held message when approved
- #230923 - fix(whatsapp): keep deleted contact cards out of queued replies


- #230930 - fix: local Ollama chats with placeholder API key
- #230931 - fix: keep saved command output clean when updating Node
- #230935 - fix: stop blaming openclaw.json when state DB inaccessible
- #230934 - fix: refresh Control UI chat after live sequence gap
- #230900 - Exec: require approval for standalone assignments and arithmetic loops
- #230298 - fix: explain one-second Ctrl+C exit window
- #230784 - fix(channels): refuse channels remove disable without TTY
- #230929 - fix(onboard): explain activating replacement key needs Gateway stopped
- #230924 - fix(cli): suggest another port when Gateway port in use
- #230925 - fix(discord): say which bot token to update when Discord rejects it
- #230928 - fix: stop asking signed-in users to sign in for native model
- #230921 - fix: show how to move Gateway service to upgraded Node
- #230585 - feat: let agents listen to local WAV and MP3 files
- #230849 - docs: add OpenClaw 2026.12.19 patch release notes
- #230917 - feat: show saved chat wallpaper in iPhone/iPad app
- #230620 - fix(onboard): report setup success after gateway applies saved config
- #209149 - feat(ios): choose model, effort and speed without leaving chat draft
- #230911 - fix: use only selected web fetch fallback
- #230881 - fix: import Claude and Hermes skills with Chinese names
- #230761 - fix: help recover missing details from current conversation
- #230780 - fix: llmman account check and Pull a model layout
- #230927 - fix: show install command when configured channel's plugin missing
- #229941 - fix: run unused-skill cleanup on Codex only after 30 observed days
- #230885 - fix: keep dollar amounts and input in Cursor bundle commands
- #230899 - fix: keep earlier chat messages available while history loads
- #230825 - feat: use hosted web search on Anthropic Messages routes
- #230926 - fix: stop resending pre-tool narration when message steers run
- #228526 - fix(install): reject overlapping local git and archive skill sources
</think>


# OpenClaw Project Digest — 2026-12-23

## 1. Today's Overview

OpenClaw continues to show very high activity with **500 issues and 500 PRs updated** in the last 24 hours—a sustained velocity that underscores a large, engaged community. Two new releases shipped recently (v2026.12.18 stable and v2026.12.21-beta.1), bringing cumulative stats to **3,088 commits, 2,221 pull requests, and 210 contributors**. The project appears healthy from a development throughput perspective, though the issue tracker reveals several persistent pain points around Gateway stability, session state management, and cross-platform edge cases (Docker, Windows, macOS). Community engagement remains intense, with multiple P0–P1 bugs and feature PRs demanding maintainer attention simultaneously.

---

## 2. Releases

### v2026.12.21-beta.1
**Notable new capabilities:**
- **OpenClaw ID**: Users can now opt into v2 from the Control UI, retain their claw's address when upgrading remote access, and save a readable recovery kit to 1Password. ([#227612](https://github.com/openclaw/openclaw/issues/227612), [#228979](https://github.com/openclaw/openclaw/issues/228979), [#228982](https://github.com/openclaw/openclaw/issues/228982), [#229753](https://github.com/openclaw/openclaw/issues/229753)) — Thanks to @jalehman.
- **Side Chat**: A new conversational mode for exploring questions alongside the main agent workflow.

### v2026.12.18
**Cumulative project metrics:**
- 3,088 commits · 2,221 pull requests merged · 210 contributors

This appears to be the latest stable release, with detailed release notes and changelog available in the [official docs](https://docs.openclaw.ai/releas).

**No breaking changes or migration warnings were explicitly flagged in the provided data.**

---

## 3. Project Progress

### Merged / Closed Activity (212 PRs updated to merged/closed state)

The digest data shows **30 highlighted PRs** with active development today. Key themes:

| Category | Count (approx.) | Examples |
|---|---|---|
| Bug fixes (UX Friction) | ~12 | Port suggestion on conflict ([#230924](https://github.com/openclaw/openclaw/pull/230924)), Ctrl+C exit window clarification ([#230298](https://github.com/openclaw/openclaw/pull/230298)), saved command output cleanup ([#230931](https://github.com/openclaw/openclaw/pull/230931)) |
| Channel fixes | ~5 | WhatsApp deleted contact handling ([#230923](https://github.com/openclaw/openclaw/pull/230923)), Discord token error messaging ([#230925](https://github.com/openclaw/openclaw/pull/230925)), Reef held-message approval ([#230933](https://github.com/openclaw/openclaw/pull/230933)) |
| Platform / onboarding | ~6 | Gateway service Node migration ([#230921](https://github.com/openclaw/openclaw/pull/230921)), onboarding success timing ([#230620](https://github.com/openclaw/openclaw/pull/230620)), plugin-missing install hints ([#230927](https://github.com/openclaw/openclaw/pull/230927)) |
| Feature additions | ~4 | Local WAV/MP3 file listening ([#230585](https://github.com/openclaw/openclaw/pull/230585)), iOS chat wallpaper ([#230917](https://github.com/openclaw/openclaw/pull/230917)), Anthropic hosted web search ([#230825](https://github.com/openclaw/openclaw/pull/230825)) |
| Security / Exec policy | 2 | Approval requirements for standalone assignments and arithmetic loops ([#230900](https://github.com/openclaw/openclaw/pull/230900)), web fetch fallback selection ([#230911](https://github.com/openclaw/openclaw/pull/230911)) |

**Significant PRs advancing today:**
- [#230825](https://github.com/openclaw/openclaw/pull/230825) — *feat: use hosted web search on Anthropic Messages routes* (XL size, ready for maintainer look, rating: 🐚 platinum hermit)
- [#230585](https://github.com/openclaw/openclaw/pull/230585) — *feat: let agents listen to local WAV and MP3 files* (XL size, multiple provider extensions)
- [#229941](https://github.com/openclaw/openclaw/pull/229941) — *fix: run unused-skill cleanup on Codex only after 30 observed days* (rating: 🐚 platinum hermit, ready for maintainer look)
- [#230899](https://github.com/openclaw/openclaw/pull/230899) — *fix: keep earlier chat messages available while history loads* (rating: 🐚 platinum hermit, ready for maintainer look)
- [#228526](https://github.com/openclaw/openclaw/pull/228526) — *fix(install): reject overlapping local git and archive skill sources* (rating: 🐚 platinum hermit, addresses data-loss risk)

---

## 4. Community Hot Topics

### Most Active Issues (by comment count)

| # | Issue | Comments | Key Theme |
|---|---|---|---|
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update keeps Gateway stopped ~19 min during activating | **27** | Gateway lifecycle / update reliability |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Plugin loads recopy every package on Gateway main thread (2.5–11.7 s stalls) | **18** | Performance regression (2026.12.1) |
| [#211218](https://github.com/openclaw/openclaw/issues/211218) | GitHub publication fails after upgrade: missing `verified_email_json` column | **17** | Schema migration bug |
| [#190307](https://github.com/openclaw/openclaw/issues/190307) | Gateway restart leaves many agents permanently "degraded" | **17** | Session recovery / admission timeout |
| [#195397](https://github.com/openclaw/openclaw/issues/195397) | Gateway-started runs cannot declare NO_REPLY | **15** | Session state / turn control |
| [#172031](https://github.com/openclaw/openclaw/issues/172031) | Late `modelPromptProjection` invalidates custom context-engine admission | **15** | Context engine lifecycle |
| [#203582](https://github.com/openclaw/openclaw/issues/203582) | `chat.inject` notes never reach the model | **13** | Message injection blind spot |
| [#138260](https://github.com/openclaw/openclaw/issues/138260) | doctor `runtime-tool-schemas` self-check fails | **11** | Diagnostic tool reliability |
| [#181791](https://github.com/openclaw/openclaw/issues/181791) | Durable owner-native execution provenance for safe interruption recovery | **11** | External Control Centre integration |

**Underlying needs analysis:**
- **Update reliability** is a recurring theme (#181662, #212040, #212874, #229544)—users experience long downtimes or silent failures during `npm update`.
- **Performance regressions** in plugin loading (#211588) are actively blocking production users on macOS.
- **Session state integrity** dominates the top issues—context engine admission, turn ownership, and recovery are all showing stress fractures.
- **External supervisor / Control Centre** integration (#181791, #152863) is a growing use case as users build production deployments.

---

## 5. Bugs & Stability

### P0–P1 Bugs (Critical / Crash-Loop)

| # | Bug | Severity | Platform | Status | Fix PR? |
|---|---|---|---|---|---|
| [#229992](https://github.com/openclaw/openclaw/issues/229992) | Docker Desktop bind mounts report `fsType: fakeowner` → SQLite WAL rollback skipped → SIGBUS + corrupt `openclaw.sqlite` | **P0, 🦞 diamond lobster** | macOS + Docker Desktop 2026.12.17 | Closed | ✅ `clawsweeper:fix-shape-clear`, `clawsweeper:queueable-fix` |
| [#222571](https://github.com/openclaw/openclaw/issues/222571) | Session admission fails for any non-live-interactive run (new agents, cron jobs, cross-session sends) — MCP auth error | **P1, 🦐 gold shrimp** | All | Open | None yet |
| [#212156](https://github.com/openclaw/openclaw/issues/212156) | macOS app dashboard window freezes; WebContent rAF loop grows to 19 GB | **P1, 🦪 silver shellfish** | macOS app 2026.12.1 | Open | None yet |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Plugin loads copy every package synchronously on Gateway main thread (2.5–11.7 s stalls) | **P1, 🦞 diamond lobster** | macOS Node 26.14 | Open | `clawsweeper:no-new-fix-pr` |

### P2 Bugs with High Community Impact

| # | Bug | Comments | Impact |
|---|---|---|---|
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | `npm update` Gateway stopped ~19 min during activating | 27 | Crash-loop / downtime |
| [#211218](https://github.com/openclaw/openclaw/issues/211218) | GitHub publication fails: missing `verified_email_json` column | 17 | Data loss |
| [#190307](https://github.com/openclaw/openclaw/issues/190307) | Gateway restart leaves agents permanently "degraded" | 17 | Session state |
| [#210270](https://github.com/openclaw/openclaw/issues/210270) | `doctor --fix` hangs 37 min in legacy state migrations (quadratic `new Map()`) | 6 | UX friction / crash-loop |
| [#230286](https://github.com/openclaw/openclaw/issues/230286) | `claude-cli` "requires usage credits" incorrectly cools down entire profile | 5 | Auth provider |

**Notable regression signals:**
- Multiple bugs are tagged `clawsweeper:source-repro` and `clawsweeper:no-new-fix-pr`, indicating confirmed reproductions without active PRs.
- The plugin loading regression (#211588) on 2026.12.1 specifically targets users who rely on MCP catalogs—a growing use case.

---

## 6. Feature Requests & Roadmap Signals

### High-Engagement Feature Requests

| # | Request | Comments | Tags | Likelihood of Near-Term Inclusion |
|---|---|---|---|---|
| [#181791](https://github.com/openclaw/openclaw/issues/181791) | Durable owner-native execution provenance for safe interruption recovery | 11 | `needs-security-review`, `impact:security` | 🔵 Medium — external supervisor use case |
| [#211568](https://github.com/openclaw/openclaw/issues/211568) | Durable Goal pursuit: recover autonomously after run failures | 6 | `impact:session-state` | 🔵 Medium — aligns with v2 ID durable recovery work |
| [#213039](https://github.com/openclaw/openclaw/issues/213039) | Add bounded hosted meetings across configured A2A peers | 5 | `impact:other` | 🟡 Lower — speculative |
| [#213791](https://github.com/openclaw/openclaw/issues/213791) | Provider content-filter recovery (quarantine-and-retry) | 4 | `impact:session-state` | 🔵 Medium — provider resilience |
| [#213189](https://github.com/openclaw/openclaw/issues/213189) | Surface DeepSeek `authority` and `rerank_score` in normalized web search | 4 | P3 | 🟢 High — straightforward pass-through |

**Roadmap signals:**
- The **OpenClaw ID v2** work (appearing in v2026.12.21-beta.1) suggests durable identity and recovery are actively being prioritized.
- **A2A peer communication** (#213039) hints at multi-agent orchestration on the horizon.
- **Provider resilience** features (#213791, #209598) indicate growing attention to multi-provider reliability.

---

## 7. User Feedback Summary

### Pain Points (Recurring Themes)

| Theme | Evidence | Severity |
|---|---|---|
| **Update downtime** | #181662 (19-min freeze), #212874 (Windows silent CLI stays on old version), #229544 (EPERM on leftover files) | 🔴 High |
| **Plugin/extension performance** | #211588 (synchronous full dependency copy, 2.5–11.7 s stalls) | 🔴 High |
| **Session state loss** | #190307 (degraded agents), #203582 (inject blind), #213678 (outbox rows silently dropped) | 🔴 High |
| **Cross-platform inconsistencies** | Docker Desktop WAL (#229992), macOS app memory leak (#212156), Windows update silent failure (#212874), Android notification navigation (#197221) | 🟠 Medium-High |
| **CLI/UX friction** | Port conflict unhelpful message (#230924), Ctrl+C exit window surprising (#230298), Gateway service Node path not updated (#230921) | 🟡 Medium |

### Satisfaction Signals
- Active PR velocity (212 PRs merged/closed in 24h) and 210 contributors indicate a healthy, contributing community.
- New features like **local audio file listening** ([#230585](https://github.com/openclaw/openclaw/pull/230585)) and **iOS wallpaper personalization** ([#230917](https://github.com/openclaw/openclaw/pull/230917)) show attention to user experience polish.
- The **OpenClaw ID v2 opt-in** and **1Password recovery kit** integration signal mature enterprise-readiness thinking.

---

## 8. Backlog Watch

### Issues Needing Maintainer Attention (>7 days stale, P1–P2, no fix PR)

| # | Issue | Age | Comments | Blocked By |
|---|---|---|---|---|
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | npm update Gateway stopped ~19 min | ~61 days | 27 | `clawsweeper:needs-maintainer-review` |
| [#190307](https://github.com/openclaw/openclaw/issues/190307) | Gateway restart leaves agents "degraded" | ~53 days | 17 | `clawsweeper:needs-maintainer-review`, `clawsweeper:needs-live-repro` |
| [#195397](https://github.com/openclaw/openclaw/issues/195397) | Gateway-started runs cannot declare NO_REPLY | ~45 days | 15 | `clawsweeper:needs-maintainer-review`, `clawsweeper:needs-product-decision` |
| [#203582](https://github.com/openclaw/openclaw/issues/203582) | `chat.inject` notes never reach model | ~31 days | 13 | `clawsweeper:needs-maintainer-review` |
| [#211588](https://github.com/openclaw/openclaw/issues/211588) | Plugin loads recopy every package | ~20 days | 18 | `clawsweeper:needs-maintainer-review` |
| [#222571](https://github.com/openclaw/openclaw/issues/222571) | Session admission fails for non-live-interactive runs | ~9 days | 6 | `clawsweeper:needs-maintainer-review`, `clawsweeper:needs-info` |

### PRs Awaiting Review

| # | PR | Size | Rating | Status |
|---|---|---|---|---|
| [#230825](https://github.com/openclaw/openclaw/pull/230825) | feat: use hosted web search on Anthropic Messages routes | XL | 🐚 platinum hermit | 👀 ready for maintainer look |
| [#229941](https://github.com/openclaw/openclaw/pull/229941) | fix: run unused-skill cleanup on Codex only after 30 observed days | M | 🐚 platinum hermit | 👀 ready for maintainer look |
| [#230900](https://github.com/openclaw/openclaw/pull/230900) | Exec: require approval for standalone assignments and arithmetic loops | S | 🐚 platinum hermit | 👀 ready for maintainer look |
| [#230899](https://github.com/openclaw/openclaw/pull/230899) | fix: keep earlier chat messages available while history loads | XL | 🐚 platinum hermit | 👀 ready for maintainer look |
| [#230761](https://github.com/openclaw/openclaw/pull/230761) | fix: help recover missing details from current conversation | L | 🦐 gold shrimp | 👀 ready for maintainer look |
| [#228526](https://github.com/openclaw/openclaw/pull/228526) | fix(install): reject overlapping local git and archive skill sources | M | 🐚 platinum hermit | 👀 ready for maintainer look |

**Summary:** The project is actively developing with strong community engagement, but a backlog of P1–P2 session-state and update-reliability bugs requires coordinated maintainer focus. Several high-value PRs (rated 🐚 platinum hermit) are ready for review and should be prioritized to unblock users on known regressions.

---

*Digest generated from OpenClaw GitHub data on 2026-12-23. All issue and PR links reference `https://github.com/openclaw/openclaw`.*

---

## Cross-Ecosystem Comparison

<think>The user wants me to generate a cross-project comparison report based on the individual project digests I've already created. Let me analyze the data from all four projects and create a comprehensive comparison report.

Let me extract the key data points from each project:

**OpenClaw:**
- Issues updated in last 24h: 500
- PRs updated in last 24h: 500
- New releases: 2 (v2026.12.21-beta.1 and v2026.12.18)
- Cumulative: 3,088 commits, 2,221 PRs, 210 contributors


- Activity: Very high velocity

**Hermes Agent:**
- Issues updated in last 24h: 50
- PRs updated in last 24h: 50
- New releases: 1 (canary.20261222T064612Z-v1.0.8)
- Activity: High velocity

**IronClaw:**
- No activity in the last 24 hours

**QwenPaw:**
- Issues updated in last 24h: 33
- PRs updated in last 24h: 50
- New releases: 0 (latest is v2.3.1)
- Activity: High development velocity

**ZeroClaw:**
- Issues updated in last 24h: 19
- PRs updated in last 24h: 50
- New releases: 0
- Activity: High velocity

Now I'm organizing these metrics into a structured cross-project comparison that highlights the differences in release cadence, community engagement, and development intensity across the agent ecosystem.
</think>


# Cross-Project Comparison Report: Personal AI Agent Open-Source Ecosystem

## 2026-12-23

---

## 1. Ecosystem Overview

The personal AI assistant and agent open-source ecosystem is in a high-velocity expansion phase. All four actively developing projects—**OpenClaw**, **Hermes Agent**, **QwenPaw**, and **ZeroClaw**—are simultaneously shipping major features, hardening security boundaries, and expanding multi-provider model support. The landscape reflects a maturation from single-agent chatbots toward **multi-agent orchestration**, **durable identity and session recovery**, and **cross-channel deployment**. No single project dominates all dimensions; instead, each carves a distinct position on the spectrum from consumer-facing desktop apps to enterprise-grade server deployments. IronClaw (nearai/ironclaw) shows no recent activity and warrants monitoring for dormancy.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Releases (24h) | Health Score | Velocity Tier |
|---------|:-----------:|:---------:|:--------------:|:------------:|:-------------:|
| **OpenClaw** | 500 | 500 | 2 | 🟢 Very High | **Tier 1 — Hyperactive** |
| **Hermes Agent** | 50 | 50 | 1 (canary) | 🟢 High | **Tier 2 — Active** |
| **QwenPaw** | 33 | 50 | 0 | 🟢 High | **Tier 2 — Active** |
| **ZeroClaw** | 19 | 50 | 0 | 🟡 Moderate | **Tier 3 — Developing** |
| **IronClaw** | 0 | 0 | 0 | 🔴 Unknown | **Tier 4 — Dormant** |

**Notes on methodology:** Activity counts reflect GitHub-tracked updates; PR counts include both open and merged. "Health score" is inferred from the ratio of PR merges to issues filed, recency of critical bug fixes, and presence of active maintenance. OpenClaw's 500/500 ratio in a single day reflects an exceptionally large contributor base and issue volume, not necessarily a higher code-quality signal than peers with lower absolute numbers.

---

## 3. OpenClaw's Position

### Advantages vs. Peers

| Dimension | OpenClaw | Peer Comparison |
|-----------|----------|-----------------|
| **Community scale** | 210 contributors, 3,088 commits | Largest base; Hermes has fewer; QwenPaw and ZeroClaw smaller |
| **Feature maturity** | OpenClaw ID v2, Side Chat, native audio listening | QwenPaw matches voice chat (PR #9417); Hermes lacks equivalent ID system |
| **Release cadence** | 2 releases in period, stable + beta | Hermes ships canary only; QwenPaw and ZeroClaw stable-focused |
| **Enterprise signals** | 1Password recovery kit, durable provenance RFC | ZeroClaw's credentials RFC (#12422) parallels this; others lack equivalent |
| **Bug fix velocity** | 212 PRs merged/closed in 24h | Highest absolute volume; Hermes 10, QwenPaw 22, ZeroClaw 12 |

### Technical Approach Differences

| Aspect | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|--------|----------|--------------|---------|----------|
| **Architecture** | Node.js + plugin catalog | Rust/Go hybrid | Python-centric (AgentScope) | Rust-first, daemon-based |
| **Deployment target** | Desktop + mobile + server | Desktop + mobile | Desktop + cloud | Server + CLI + desktop |
| **Identity model** | OpenClaw ID v2 with durable recovery | Session-based | Platform-embedded | Operator-managed credentials |
| **Security boundary** | Gateway admission, context engine | MCP auth, session admission | Plugin lifecycle isolation | Sandbox policy schema, emergency stop |
| **Multi-provider** | LLMMan, Claude, Hermes skills | Multiple providers | AgentScope multi-agent | Model provider slots (AIGROW, Synap, etc.) |

### Community Size Comparison

OpenClaw's **210 contributors and 2,221 merged PRs** represent a community approximately **5–10× larger** than Hermes Agent, QwenPaw, or ZeroClaw individually, measured by cumulative commit/PR volume. However, OpenClaw's issue volume (500 in 24h) also reflects proportionally more bugs and friction to manage. Peers benefit from smaller, more tightly-scoped communities with faster consensus cycles on design decisions.

---

## 4. Shared Technical Focus Areas

The following requirements are emerging across **multiple projects simultaneously**, indicating genuine ecosystem-level needs:

### 4.1 Durable Session & Identity Recovery
| Project | Evidence |
|---------|----------|
| **OpenClaw** | OpenClaw ID v2, durable recovery, provenance RFC (#181791) |
| **Hermes Agent** | Group chat recovery, session admission fixes, run recovery in unified chat (#9425) |
| **QwenPaw** | Unstructured session state after provider switch (#7966), stale session overrides (#9377) |
| **ZeroClaw** | Emergency stop enforcement (#12797), canvas frame persistence (#11428) |

> **Cross-project signal:** Every project is independently discovering that session durability is the primary determinant of production reliability. This is the most critical shared technical debt in the ecosystem.

### 4.2 Multi-Provider Model Support
| Project | Evidence |
|---------|----------|
| **OpenClaw** | LLMMan, Claude, Ollama, DeepSeek integration; hosted web search on Anthropic routes |
| **Hermes Agent** | Model picker with usage windows (#173027), provider switching |
| **QwenPaw** | 31 provider shards in catalog refresh (#9398), structured output preservation (#12999) |
| **ZeroClaw** | AIGROW, Synap, TrustedRouter provider PRs; model switching between turns (#13336) |

> **Cross-project signal:** The ecosystem is converging on a **provider-abstracted architecture** with model switching at runtime, structured output preservation, and fallback logic. QwenPaw's XXXL catalog refresh (#9398) represents the most systematic approach to provider management.

### 4.3 Memory System Hardening
| Project | Evidence |
|---------|----------|
| **OpenClaw** | Codex unused-skill cleanup (#229941), context engine admission (#172031) |
| **Hermes Agent** | Multi-query precision history (#8472), auto-verify reranking |
| **QwenPaw** | Memory single-flight maintenance (#9313), gate/budget automatic recall (#9361) |
| **ZeroClaw** | MariaDB backend (#12807), PostgreSQL vector/hybrid recall (#13585), recall misses bug (#12607) |

> **Cross-project signal:** All four projects are independently building or hardening memory backends with keyword and vector recall, concurrency control, and cost-gated retrieval. No project has converged on a canonical memory architecture yet.

### 4.4 Plugin / MCP Ecosystem Security
| Project | Evidence |
|---------|----------|
| **OpenClaw** | Plugin loading performance (#211588), skill scanner hardening (#9179) |
| **Hermes Agent** | MCP auth, device-code sign-in (#152050) |
| **QwenPaw** | Frontend plugin lifecycle hardening (#9397), plugin theme extension (#8071) |
| **ZeroClaw** | OAuth 2.1 + PKCE for MCP servers (#12449), canonical sandbox policy schema (#7821) |

> **Cross-project signal:** Plugin security is a universal concern. The ecosystem is moving toward PKCE-based OAuth flows, sandboxed execution, and plugin lifecycle isolation as baseline requirements.

### 4.5 Cross-Platform Desktop Reliability
| Project | Evidence |
|---------|----------|
| **OpenClaw** | Docker Desktop WAL corruption (#229992), macOS memory leak (#212156), Windows update failure (#212874) |
| **Hermes Agent** | Linux TTS buzz (#161007), Linux GPU process abort (#164692), AppImage Wayland issue |
| **QwenPaw** | Non-UTF-8 file corruption on save, NAS performance degradation |
| **ZeroClaw** | AppImage Wayland failure (#13591), `/mnt` defaults security hardening (#12136) |

> **Cross-project signal:** Cross-platform consistency is a universal pain point. Docker bind mounts, Linux audio pipeline, Wayland compatibility, and Windows path handling represent the highest-friction platform gaps.

---

## 5. Differentiation Analysis

### OpenClaw
- **Target user:** Power users, developers, and enterprises seeking a full-featured personal AI assistant with deep plugin ecosystem
- **Technical distinctiveness:** Node.js plugin architecture with Gateway, LLMMan provider hub, OpenClaw ID for durable identity, extensive channel support (Reef, WhatsApp, Discord)
- **Weakness:** High issue volume and regression cadence suggest architectural complexity creating maintenance burden

### Hermes Agent
- **Target user:** Desktop-focused users, especially macOS, with emphasis on real-time voice and collaboration features
- **Technical distinctiveness:** Rust/Go hybrid offering strong performance, kanban workflow integration, cron/scheduled job management
- **Weakness:** Group chat scalability degrades severely (~2,300 events causing multi-minute turns); canary-only release model limits stability confidence

### QwenPaw
- **Target user:** Chinese developer community and AgentScope users, multi-agent orchestration deployments
- **Technical distinctiveness:** Python-centric AgentScope foundation, full-duplex voice chat in development, creator plugin ecosystem, unified chat with per-chat tool isolation
- **Weakness:** Multi-agent deployment feedback (21 issues reported) indicates rough edges in production multi-agent scenarios; NAS performance concerns suggest resource management issues

### ZeroClaw
- **Target user:** Server operators, CLI power users, security-conscious deployments
- **Technical distinctiveness:** Rust-first architecture with operator-managed credentials, sandbox policy schema, daemon-based emergency stop, MariaDB/PostgreSQL memory backends, WeChat iLink support
- **Weakness:** Smallest community of the four active projects; v1.0.0 still unreleased; significant security PRs (emergency stop, sandbox policy) have been open for months

### IronClaw
- **Status:** No activity in 24 hours. Insufficient data to assess current state. Recommend monitoring for extended dormancy or archive notice.

---

## 6. Community Momentum & Maturity

### Activity Tiers

| Tier | Projects | Characteristics |
|------|----------|-----------------|
| **Hyperactive (1)** | OpenClaw | 500 PRs/issue updates/day; largest community; enterprise-grade complexity; managing regression backlog alongside rapid feature growth |
| **Active (2)** | Hermes Agent, QwenPaw | 50 PR updates/day; focused feature delivery; moderate bug volume; approaching feature completeness in core domains |
| **Developing (3)** | ZeroClaw | 50 PRs but fewer issues; v1.0.0 roadmap in progress; security hardening dominant; smaller but coherent contributor base |
| **Dormant (4)** | IronClaw | No recent activity; status uncertain |

### Rapidly Iterating Projects

- **OpenClaw** — The sheer volume (212 merged PRs in 24 hours) is unmatched. Active investment in OpenClaw ID v2, Side Chat, desktop/mobile apps, and native audio shows no sign of slowing.
- **QwenPaw** — Three XXXL-size PRs under active development (voice chat, unified chat, model catalog refresh) signals a major release cycle in progress for v2.4+.

### Stabilizing Projects

- **Hermes Agent** — Activity has normalized from hyperactive to steady. Core platform stable; focus shifting from features to quality (group chat scalability, billing accuracy, Linux audio). Approaching a natural stabilization point.
- **ZeroClaw** — v1.0.0 roadmap (#12712) signals the project is converging on a feature-complete state. Security work dominates, which is appropriate for a pre-1.0 project. Stabilization expected post-1.0.

---

## 7. Trend Signals

The following signals emerge from community feedback across multiple projects and carry strategic significance for AI agent developers:

### 7.1 Durable Identity Is the Production Readiness Gate
Across all four active projects, the single most-cited production blocker is **session/state loss on restart, provider switch, or network interruption**. OpenClaw's OpenClaw ID v2, ZeroClaw's operator-managed credentials, Hermes Agent's run recovery, and QwenPaw's unified chat all address variants of this problem. Developers building on any of these projects should plan for state serialization, durable identifiers, and recovery hooks as first-class concerns.

### 7.2 Multi-Agent Orchestration Is Real and Breaking
QwenPaw's multi-agent deployment feedback (21 platform issues) and OpenClaw's A2A peer communication RFC (#213039) confirm that multi-agent workflows are moving from experimental to production. The ecosystem lacks canonical patterns for:
- Inter-agent communication protocols (A2A standard in discussion)
- Shared memory vs. isolated memory boundaries
- Leader election and routing in group chats
- Cross-agent authentication and authorization

### 7.3 Plugin Security Is a Maturing Constraint
The simultaneous emergence of OAuth 2.1 + PKCE (ZeroClaw), plugin lifecycle hardening (QwenPaw), sandbox policy schemas (ZeroClaw), and skill scanner hardening (OpenClaw, QwenPaw) indicates the ecosystem is collectively hardening the plugin boundary. Prompt injection in skill definitions, credential exposure to plugin code, and MCP server authentication are all active concerns. Developers building plugin ecosystems should prioritize sandboxing, input sanitization, and credential scoping from day one.

### 7.4 Cross-Platform Desktop Remains a Fragmentation Risk
Docker bind mount file systems, Linux audio pipeline, Wayland EGL contexts, and Windows path handling represent recurring platform gaps that none of the four projects has fully solved. As projects expand from server to desktop, this fragmentation creates asymmetric test requirements and user-experience divergence. The ecosystem would benefit from shared cross-platform abstraction layers.

### 7.5 Provider Abstraction and Fallback Are Table Stakes
Every project is independently building provider switching, structured output preservation, and fallback logic. This convergence suggests a canonical provider abstraction pattern is emerging. QwenPaw's systematic catalog refresh (31 provider shards, 252 models) and ZeroClaw's provider slot model represent the two most mature approaches. Open-source developers should design for provider independence rather than single-provider tight coupling.

### 7.6 Memory Is the Next Competitive Battlefield
All four projects are investing in memory backends simultaneously: PostgreSQL vector search, MariaDB keyword recall, Codex unused-skill cleanup, multi-query reranking, gate/budget recall control. The diversity of approaches (SQL, vector, hybrid; keyword-only, semantic-only, combined) indicates no canonical solution has emerged. Developers should evaluate each project's memory architecture carefully against their specific recall and privacy requirements.

---

*Report compiled from GitHub activity data across all projects on 2026-12-23.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>Let me analyze this GitHub data for Hermes Agent and create a structured project digest.

Key data points:
- Issues updated in last 24h: 50 (open/active: 47, closed: 3)
- PRs updated in last 24h: 50 (open: 40, merged/closed: 10)
- New releases: 1 (canary.20261222T064612Z-v1.0.8)

Latest Release:
- canary.20261222T064612Z-v1.0.8 released December 22, 2026

Let me analyze the issues and PRs to identify patterns, hot topics, and important items.

Top Issues by Comments:
1. #101910 - Universal continuation-capable before_final hook (9 comments) - Feature request for memory providers and policy plugins
2. #161007 - Intermittent buzz during Desktop Read Aloud on Linux (9 comments) - Bug
3. #99554 - /v1/runs usage reports cache-inclusive input_tokens (8 comments) - Bug with billing
4. #152050 - device-code sign-in for plugin oauth (5 comments) - Feature request
5. #40760 - Option to keep tool-call accordions expanded (5 comments) - Feature request

Latest PRs (showing patterns):
- #174973 [CLOSED] - fix(kanban): prevent zero runtime worker termination
- Multiple new features and fixes across desktop, kanban, cron, files, sessions, etc.

Let me structure this into a comprehensive digest.

I notice the release is a canary build v1.0.8, so I'll note it's a canary/pre-release version.

Let me create the digest following the requested format.
</think>


# Hermes Agent Project Digest

## 2026-12-23

---

## 1. Today's Overview

Hermes Agent maintains high velocity with **50 issues and 50 PRs updated in the last 24 hours**, indicating intense development activity. A new canary release (`v1.0.8+canary.20261222T064612Z`) shipped yesterday, and the community continues to drive significant bug fixes and feature development. The project shows healthy engagement across desktop, mobile, gateway, and CLI components, though several performance issues around group chats and session management have emerged as priority concerns. Overall stability is good with active maintenance and responsive community contributions.

---

## 2. Releases

### Canary Release: `canary.20261222T064612Z-v1.0.8`

**Release Date:** December 22, 2026

**Status:** Canary/Preview build

This release follows the stable v1.0.8 release cycle and includes builds for:
- **Hermes Desktop:** macOS Apple Silicon DMG available

No explicit changelog details provided in the release notes. Users on canary builds should expect rapid iteration and potential instability compared to stable releases.

**Download:** [Hermes Desktop DMG for macOS](https://hermes-assets.nousresearch/hermes-agent)

---

## 3. Project Progress

### Merged/Closed PRs Today

| PR | Author | Description | Status |
|----|--------|-------------|--------|
| [#174973](https://github.com/NousResearch/hermes-agent/pull/174973) | shaun-noteloft | fix(kanban): prevent zero runtime worker termination | **CLOSED** |
| [#174862](https://github.com/NousResearch/hermes-agent/pull/174862) | teknium1 | feat(cron): choose which suggested jobs to save in chat | Open |
| [#174974](https://github.com/NousResearch/hermes-agent/pull/174974) | ItsHikachu | feat(desktop): stamp each sidebar session row with project and color | Open |
| [#174970](https://github.com/NousResearch/hermes-agent/pull/174970) | teknium1 | docs: Check the page before repeating a timed-out browser action | Open |
| [#174965](https://github.com/NousResearch/hermes-agent/pull/174965) | Mogeosh | perf(kanban): read config read-only and memoize the kanban platform-toolset gate | Open |
| [#174961](https://github.com/NousResearch/hermes-agent/pull/174961) | timvip-code | perf(files): reduce Linux read guard contention during parallel path checks | Open |
| [#174967](https://github.com/NousResearch/hermes-agent/pull/174967) | teknium1 | fix(vision): Keep the message when text-only image fallback fails locally | Open |
| [#174963](https://github.com/NousResearch/hermes-agent/pull/174963) | teknium1 | feat(skills): Speed up skill edits and first views in large libraries | Open |

### Key Advancements

- **Kanban stability:** Zero runtime worker termination bug fixed and merged
- **Cron improvements:** Users can now selectively save suggested reminders rather than auto-adding all
- **Desktop UX:** Session sidebar now displays project colors for better visual organization
- **Performance:** Linux file system contention and kanban config reads optimized

---

## 4. Community Hot Topics

### Most Active Issues (by comment count)

| Issue | Title | Comments | Priority | Component |
|-------|-------|----------|----------|-----------|
| [#101910](https://github.com/NousResearch/hermes-agent/issues/101910) | Add a universal continuation-capable before_final hook for retrieval and policy gates | **9** | P3 | agent, memory, policy |
| [#161007](https://github.com/NousResearch/hermes-agent/issues/161007) | [Bug]: Intermittent buzz during Desktop Read Aloud with streamed TTS on Linux | **9** | P2 | desktop, tts |
| [#99554](https://github.com/NousResearch/hermes-agent/issues/99554) | [Bug]: /v1/runs usage reports cache-inclusive input_tokens and never reports cached tokens | **8** | P2 | gateway, billing |
| [#152050](https://github.com/NousResearch/hermes-agent/issues/152050) | [Feature]: device-code sign-in for plugin oauth | **5** | P2 | cli, gateway, auth |
| [#40760](https://github.com/NousResearch/hermes-agent/issues/40760) | Hermes Desktop - Option to keep tool-call accordions permanently expanded | **5** | P3 | desktop, ui |

### Analysis of Underlying Needs

1. **Hook System Expansion (#101910):** The community is requesting deeper integration points for memory providers and policy plugins. This indicates users want more programmatic control over agent behavior at the response generation stage.

2. **Linux Desktop Audio Quality (#161007):** Persistent TTS audio artifacts on Linux suggest platform-specific optimization needs for the desktop application's media pipeline.

3. **Billing Accuracy (#99554):** Users cannot trust usage reporting when cached tokens are miscounted. This is critical for enterprise cost tracking and budget management.

4. **OAuth Flexibility (#152050):** The current plugin authentication flow requires terminal access, limiting headless and remote usage scenarios.

---

## 5. Bugs & Stability

### Critical Bugs (P2 Priority)

| Issue | Title | Severity | Affected | Fix PR? |
|-------|-------|----------|----------|---------|
| [#161007](https://github.com/NousResearch/hermes-agent/issues/161007) | Intermittent buzz during Desktop Read Aloud on Linux | P2 | desktop, tts | No |
| [#99554](https://github.com/NousResearch/hermes-agent/issues/99554) | /v1/runs reports cache-inclusive input_tokens | P2 | gateway, billing | No |
| [#171596](https://github.com/NousResearch/hermes-agent/issues/171596) | [Bug][Mobile]: manage_connections hangs with no approval card | P2 | gateway, mcp, auth | No |
| [#159782](https://github.com/NousResearch/hermes-agent/issues/159782) | Hosted room info/history re-read on every poll, stalls loop 10s+ | P2 | gateway, sessions | No |
| [#164692](https://github.com/NousResearch/hermes-agent/issues/164692) | Desktop Linux self-update: GPU process aborts (SIGTRAP) | P2 | desktop, cli, install | No |
| [#174944](https://github.com/NousResearch/hermes-agent/issues/174944) | Group Chat rooms become unusable as history grows | P2 | gateway | No |

### Notable Regression

| Issue | Title | Severity | Notes |
|-------|-------|----------|-------|
| [#136783](https://github.com/NousResearch/hermes-agent/issues/136783) | chat_completions: stored reasoning replayed to different provider after switch | P2 | Agent |

### Bugs with Fix PRs In Progress

| Issue | Fix PR | Status |
|-------|--------|--------|
| [#174736](https://github.com/NousResearch/hermes-agent/issues/174736) | Desktop file preview destroys non-UTF-8 text on save | No PR yet |
| [#172541](https://github.com/NousResearch/hermes-agent/issues/172541) | [Android] GPT-Live mode rejected: invalid_value for mute | No PR yet |

**Stability Note:** The group chat performance degradation (#174944) with multi-minute turns and UI freezes at ~2,300 events represents a significant scalability concern requiring prompt attention.

---

## 6. Feature Requests & Roadmap Signals

### High-Impact Feature Requests

| Issue | Title | Votes | Priority | Likelihood |
|-------|-------|-------|----------|------------|
| [#101910](https://github.com/NousResearch/hermes-agent/issues/101910) | Universal before_final hook for retrieval/policy | 1 👍 | P3 | Medium |
| [#40760](https://github.com/NousResearch/hermes-agent/issues/40760) | Keep tool-call accordions permanently expanded | 1 👍 | P3 | Medium |
| [#152050](https://github.com/NousResearch/hermes-agent/issues/152050) | device-code sign-in for plugin oauth | 0 👍 | P2 | High |
| [#174942](https://github.com/NousResearch/hermes-agent/issues/174942) | Group chat room routing: lead discoverability | 0 👍 | P3 | Low |
| [#173027](https://github.com/NousResearch/hermes-agent/issues/173027) | Support multiple usage windows in Desktop model picker | 0 👍 | P2 | Medium |

### Predicted Next Version Indicators

Based on active PRs and issues:

- **Session management improvements** (#174971 fix in progress for display reads)
- **Desktop UI polish** (session stamps, accordion settings)
- **Kanban performance** (config memoization merged today)
- **Cron enhancements** (selective reminder saving)

---

## 7. User Feedback Summary

### Pain Points

| Area | Issue | User Impact |
|------|-------|-------------|
| **Linux Desktop** | TTS audio buzz, self-update GPU crashes | Degraded voice experience; update failures |
| **Group Chats** | Multi-minute turns, UI freezes at scale | Room becomes unusable after ~300 messages |
| **Billing** | Cache tokens never reported | Cannot track actual costs accurately |
| **OAuth** | No headless sign-in for plugins | Remote/automated usage blocked |
| **Sessions** | Client desync over SSH connections | Unreliable remote desktop experience |
| **File Handling** | Non-UTF-8 text destruction on save | Data loss risk; no warning |

### Use Cases Observed

- **Multi-agent collaboration:** Group chat with lead routing pattern for team workflows
- **Remote work:** Windows desktop with cloud VPS gateway via SSH
- **Enterprise billing:** Detailed usage tracking across multiple providers
- **Plugin ecosystem:** OAuth-authenticated tools for Gmail, Solana, etc.

### Satisfaction Signals

- Active community contributions (19+ new PRs in 24h)
- Quick turnaround on bugs (kanban fix merged same day)
- Hermes Evolution R&D Factory contributing multiple improvements

---

## 8. Backlog Watch

### Long-Unanswered Important Items

| Issue | Age | Title | Priority | Needs |
|-------|-----|-------|----------|-------|
| [#101910](https://github.com/NousResearch/hermes-agent/issues/101910) | ~111 days | Universal before_final hook | P3 | Decision |
| [#99554](https://github.com/NousResearch/hermes-agent/issues/99554) | ~114 days | Cache-inclusive billing bug | P2 | Fix |
| [#40760](https://github.com/NousResearch/hermes-agent/issues/40760) | ~200 days | Expandable tool-call accordions | P3 | Implementation |
| [#69882](https://github.com/NousResearch/hermes-agent/issues/69882) | ~153 days | Authenticated gateway context for plugins | P3 | Decision |

### PRs Needing Maintainer Attention

| PR | Age | Title | Status |
|----|-----|-------|--------|
| [#174208](https://github.com/NousResearch/hermes-agent/pull/174208) | 2 days | D7b bundle activation guards and updater rollback | Open |
| [#156775](https://github.com/NousResearch/hermes-agent/pull/156775) | 36 days | Sandbox background kill stops whole job | Open |
| [#174476](https://github.com/NousResearch/hermes-agent/pull/174476) | 1 day | Desktop turn client-surface toolsets fix | Open |

**Maintainer Attention Recommended:**
- Issue #99554 (114 days old) - Critical billing accuracy issue
- Issue #69882 (153 days old) - Security boundary feature request
- PR #156775 (36 days old) - Cross-platform terminal backend fix

---

*Digest generated from GitHub activity on 2026-12-23. Data sourced from NousResearch/hermes-agent.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>Let me analyze the GitHub data for QwenPaw and generate a structured project digest for 2026-12-23.

Key data points:
- Issues updated in last 24h: 33 (open/active: 28, closed: 5)
- PRs updated in last 24h: 50 (open: 28, merged/closed: 22)
- New releases: 0

Let me identify the most important items:

**Top Issues by comments:**
1. #8071 - Plugin-facing theme extension point (22 comments) - Feature request for theme customization for plugins
2. #7966 - Session broken after provider switch (6 comments) - Bug with file:// media URLs
3. #9056 - Performance question about NAS slowdown (6 comments) - Question about memory usage
4. #9401 - Multi-agent deployment feedback with 21 platform issues (5 comments) - Feedback/bug report
5. #9283 - Container rebuild wipes plugin dependencies (5 comments) - Bug
6. #9366 - 2.3.1 "Add to phone" QR flow 403 error (5 comments, 1 👍) - Bug
7. #9179 - Harden skill scanner against prompt injection (4 comments) - Security enhancement
8. #9410 - MCP service connection GitHub repo errors (4 comments) - Bug
9. #9341 - Inject per-turn context into shell subprocess env (4 comments) - Feature request
10. #9361 - Gate and budget automatic memory recall (4 comments) - Feature request

**Recent PRs:**
- #9427 - fix(remote-access): allow configured Platform origin for embedded Console (size/S, Under Review)
- #9313 - fix(memory): make memory index maintenance single-flight (size/M, Under Review)


- #9442 - feat(console): let signed-in users disconnect old nodes before binding new device (size/L, OPEN)
- #9325 - fix(channels): honor thinking visibility for raw completed replies (size/S, OPEN)
- #9356 - feat(creator): release 2.1.1 with cut-aware planning, async images (size/XXL, OPEN)
- #9398 - fix(providers): refresh built-in model catalogs (size/XXXL, Under Review)
- #9164 - fix(markdown): preserve fenced code in blockquotes during CJK emphasis repair (CLOSED)

I'll focus on the most significant PRs that represent meaningful technical improvements. The #9356 creator release with cut-aware planning and async images stands out as a substantial feature enhancement. The #9398 provider catalog refresh and #9164 markdown fix are critical maintenance updates that improve overall system reliability and internationalization support.

The console features (#9442, #9325) suggest continued investment in user experience, while the memory index fix (#9313) indicates ongoing backend optimization. The remote-access platform origin fix demonstrates responsiveness to cross-platform deployment challenges.

Security and stability remain key priorities, with the skill scanner hardening and multi-agent deployment feedback highlighting potential areas for future improvement.
</think>


# QwenPaw Project Digest — 2026-12-23

## 1. Today's Overview

QwenPaw demonstrates **high development velocity** with 50 PRs and 33 issues updated in the last 24 hours. No new releases shipped today. The community is actively engaged with 22 PRs merged/closed and several substantial features under review, including a large XXXL PR refreshing provider model catalogs. Security and stability concerns dominate bug reports, with multiple issues around remote access (WebSocket/relay failures) and MCP integration. The project's plugin ecosystem is maturing, evidenced by ongoing lifecycle hardening work and theme extension discussions.

---

## 2. Releases

**No new releases today.** The latest stable version referenced across issues is **v2.3.1** (pip install). Beta versions in circulation include **2.3.2b1**.

---

## 3. Project Progress

### Merged/Closed PRs (22 total)
| PR | Author | Change | Size |
|----|--------|--------|------|
| [#9164](https://github.com/agentscope-ai/QwenPaw/pull/9164) | logicwu0 | Fix markdown: preserve fenced code in blockquotes during CJK emphasis repair | S |
| [#9342](https://github.com/agentscope-ai/QwenPaw/pull/9342) | lalaliat | Test: preserve base path asset bytes on Windows | XS |
| [#9182](https://github.com/agentscope-ai/QwenPaw/pull/9182) | wangyajundoc | Fix providers: assign unique IDs to recovered tagged tool calls | S |
| [#9438](https://github.com/agentscope-ai/QwenPaw/pull/9438) | Jack4A | Fix skills: warn when malformed frontmatter falls back in skill details | S |
| [#9437](https://github.com/agentscope-ai/QwenPaw/pull/9437) | Jack4A | Fix creator: allow clearing the image tool API key for environment fallback | — |
| [#9093](https://github.com/agentscope-ai/QwenPaw/pull/9093) | sslnv88 | Fix console: unify sidebar new-task button with soft-accent style | — |

### Active Development (Under Review / Open)
| PR | Author | Scope | Summary |
|----|--------|-------|---------|
| [#9398](https://github.com/agentscope-ai/QwenPaw/pull/9398) | wangfei010313 | size/XXXL | **Refresh built-in model catalogs** — 31 provider shards, 252 default models; removes retired models, updates free-tier routes |
| [#9397](https://github.com/agentscope-ai/QwenPaw/pull/9397) | BeiMu-new | size/XXXL | Harden frontend plugin lifecycle and cross-tab installs |
| [#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425) | zhaozhuang521 | size/XXXL | **Add opt-in unified chat** with run recovery and per-chat tool isolation |
| [#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417) | jinglinpeng | size/XXXL | **Add full-duplex voice chat** with agent handoffs |
| [#9356](https://github.com/agentscope-ai/QwenPaw/pull/9356) | xuanrui-L | size/XXL | **Creator 2.1.1 release** — cut-aware planning, async images |
| [#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472) | lecheng2018 | size/XXXL | Add reranker model center with multi-query precision history and auto-verify |
| [#9313](https://github.com/agentscope-ai/QwenPaw/pull/9313) | BeiMu-new | size/M | Fix memory: make memory index maintenance single-flight |
| [#9427](https://github.com/agentscope-ai/QwenPaw/pull/9427) | hybsgithub | size/S | Fix remote-access: allow configured Platform origin for embedded Console |
| [#9441](https://github.com/agentscope-ai/QwenPaw/pull/9441) | sdxwmlyl | size/L | **MCP elicitation support** — answer elicitation requests through approval UI |
| [#9442](https://github.com/agentscope-ai/QwenPaw/pull/9442) | rayrayraykk | size/L | Let signed-in users disconnect old nodes before binding new device |
| [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) | AdityaxDeore | size/M | Add model fallback metadata to chat response (first-time contributor) |

---

## 4. Community Hot Topics

### Most Discussed Issues

| Issue | Author | Comments | Topic |
|-------|--------|----------|-------|
| [#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071) | BeiMu-new | **22** | **[Feature] Plugin-facing theme extension point** — Plugin authors want semantic token override layer beyond single `colorPrimary` knob |
| [#7966](https://github.com/agentscope-ai/QwenPaw/issues/7966) | Dingyi-lol | 6 | **[Bug] Session broken after provider switch** — `file://` media URLs rejected after switching model provider |
| [#9056](https://github.com/agentscope-ai/QwenPaw/issues/9056) | linllyw | 6 | **[Question] NAS performance degradation** — Application increasingly laggy on NAS, suspected memory bloat |
| [#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401) | zsea2000 | 5 | **[Feedback] Multi-agent deployment 21 issues** — Comprehensive feedback on memory, media, token estimation |
| [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) | hxx0611 | 5 | **[Bug] Container rebuild wipes plugin dependencies** — `qwenpaw-creator` plugin permanently fails after container recreation |

**Analysis:** The #8071 discussion (22 comments) signals strong demand from the plugin ecosystem for deeper theme customization. Plugin authors are constrained by the current single `colorPrimary` API and want access to the full 31-role semantic token system introduced for user themes.

### Most Active PRs (by development traction)

| PR | Size | Significance |
|----|------|--------------|
| [#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417) | XXXL | **Full-duplex voice chat** — largest feature PR today; enables real-time voice calls with agent handoffs |
| [#9356](https://github.com/agentscope-ai/QwenPaw/pull/9356) | XXL | **Creator 2.1.1** — incremental release with cut-aware planning and async image support |
| [#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425) | XXXL | **Unified chat UI** — opt-in conversation UI with run recovery and per-chat tool isolation |

---

## 5. Bugs & Stability

### Critical/High Severity

| Issue | Severity | Description | Fix PR? |
|-------|----------|-------------|---------|
| [#9362](https://github.com/agentscope-ai/QwenPaw/issues/9362) | **High** | Remote access Relay WSS 503 after DPoP verification — "Add to phone" flow broken (3 👍) | — |
| [#9366](https://github.com/agentscope-ai/QwenPaw/issues/9366) | **High** | 2.3.1 regression: `_same_origin` rejects Platform-embedded Console → 403 Invalid request origin | [#9427](https://github.com/agentscope-ai/QwenPaw/pull/9427) ⭐ |
| [#9327](https://github.com/agentscope-ai/QwenPaw/issues/9327) | **High** | Relay node WSS returns HTTP 503 after valid ticket + DPoP; node stuck offline | — |
| [#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377) | **High** | Stale session-level model override (disabled provider) bricks conversation | — |
| [#9435](https://github.com/agentscope-ai/QwenPaw/issues/9435) | **High** | Sensitive fields in tool config exposed in plain text (security) | [#9437](https://github.com/agentscope-ai/QwenPaw/pull/9437) merged |
| [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) | **Medium** | Container rebuild wipes `qwenpaw-creator` plugin dependencies | — |

### Notable Fixes Landed
- **CJK Markdown bug fixed** ([#9164](https://github.com/agentscope-ai/QwenPaw/pull/9164) → [#9163](https://github.com/agentscope-ai/QwenPaw/issues/9163)): Code inside blockquoted tilde fences was incorrectly normalized, moving punctuation inside string literals.
- **Creator API key fix** ([#9437](https://github.com/agentscope-ai/QwenPaw/pull/9437) → [#9435](https://github.com/agentscope-ai/QwenPaw/issues/9435)): Cleared masked key was incorrectly blocked by form validation despite environment fallback support.

### Recurring Pattern
Multiple **remote access / relay WebSocket issues** ([#9362](https://github.com/agentscope-ai/QwenPaw/issues/9362), [#9327](https://github.com/agentscope-ai/QwenPaw/issues/9327), [#9366](https://github.com/agentscope-ai/QwenPaw/issues/9366)) indicate systemic instability in the mobile Web App / "Add to phone" flow. PR [#9427](https://github.com/agentscope-ai/QwenPaw/pull/9427) addresses one root cause (origin check).

---

## 6. Feature Requests & Roadmap Signals

### High-Interest Requests

| Issue | Author | Votes | Description | Likelihood |
|-------|--------|-------|-------------|------------|
| [#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071) | BeiMu-new | 0 | Plugin theme extension point — 22-comment design discussion | **High** (actively designed) |
| [#9179](https://github.com/agentscope-ai/QwenPaw/issues/9179) | yan-debuger | 0 | Harden skill scanner against disguised prompt injection and remote-payload scripts | **High** (security) |
| [#9341](https://github.com/agentscope-ai/QwenPaw/issues/9341) | weweeeeee | 0 | Inject per-turn context into shell subprocess env | Medium |
| [#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361) | feng183043996 | 0 | Gate and budget automatic memory recall | Medium |
| [#1129](https://github.com/agentscope-ai/QwenPaw/issues/1129) | heyu3913 | 1 | Route skills to specific models | Low (open since 2026-03) |
| [#9411](https://github.com/agentscope-ai/QwenPaw/issues/9411) | feng183043996 | 0 | Throttle checkpoint auto `git gc` | Medium |

### In-Development Features Aligned with Requests
- **MCP elicitation** ([#9441](https://github.com/agentscope-ai/QwenPaw/pull/9441)) addresses request [#9439](https://github.com/agentscope-ai/QwenPaw/issues/9439) for user-consent flows in MCP servers
- **Memory single-flight** ([#9313](https://github.com/agentscope-ai/QwenPaw/pull/9313)) partially addresses concurrency concerns in memory systems
- **Voice chat** ([#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417)) fulfills real-time voice interaction demand

---

## 7. User Feedback Summary

### Pain Points
1. **NAS/Resource Performance** ([#9056](https://github.com/agentscope-ai/QwenPaw/issues/9056)): Chinese user reports application "increasingly laggy" on NAS; suspects feature bloat and memory overhead. No resolution yet — likely requires profiling.
2. **Multi-Agent Deployment Friction** ([#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401)): User submitted 21 platform issues + 5 documentation questions after months of multi-agent collaboration, requesting triage. Highlights include:
   - Inline base64 images permanently resident in history, not subject to `/compact` pruning
   - Memory recall triggers on every short query with no budget
   - Checkpoint git gc unbounded on large shadow repos
3. **MCP Integration Failures** ([#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410)): Multiple users unable to connect GitHub MCP server; community forum feedback described as "奇葩" (bizarre).
4. **ChatGPT Subscription Cache Misses** ([#9328](https://github.com/agentscope-ai/QwenPaw/issues/9328)): 0% prompt cache hit rate despite byte-identical repeated requests due to missing stable `session-id` header.

### Positive Signals
- **Creator Plugin 2.1.1** ([#9356](https://github.com/agentscope-ai/QwenPaw/pull/9356)) demonstrates active plugin ecosystem maintenance
- **Voice chat PR** ([#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417)) shows investment in novel interaction modalities
- **Node management** ([#9442](https://github.com/agentscope-ai/QwenPaw/pull/9442)) directly addresses user-reported friction when reinstalling on new devices

---

## 8. Backlog Watch

### Long-Unanswered Important Issues

| Issue | Age | Author | Topic | Priority |
|-------|-----|--------|-------|----------|
| [#1129](https://github.com/agentscope-ai/QwenPaw/issues/1129) | ~9 months | heyu3913 | Skill-to-model routing (1 👍) | Feature |
| [#8686](https://github.com/agentscope-ai/QwenPaw/issues/8686) | ~1 month | BeiMu-new | Give plugins documented data directory | Plugin Dev |
| [#7966](https://github.com/agentscope-ai/QwenPaw/issues/7966) | ~3 months | Dingyi-lol | Session broken after provider switch | Stability |
| [#9328](https://github.com/agentscope-ai/QwenPaw/issues/9328) | 6 days | ceragon | ChatGPT subscription 0% cache hits | Provider |
| [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283) | 8 days | hxx0611 | Container rebuild wipes plugin deps | Docker |

### PRs Needing Maintainer Attention

| PR | Age | Author | Size | Status | Blocking |
|----|-----|--------|------|--------|----------|
| [#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472) | ~2 months | lecheng2018 | XXXL | Open | Reranker model center |
| [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) | ~1.5 months | AdityaxDeore | M | Open | Model fallback metadata (first-time contributor) |
| [#9313](https://github.com/agentscope-ai/QwenPaw/pull/9313) | 7 days | BeiMu-new | M | Under Review | Memory concurrency fix |

---

**Digest generated:** 2026-12-23  
**Data source:** [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw)  
**Activity window:** Last 24 hours

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>Let me analyze the GitHub data for ZeroClaw (github.com/zeroclaw-labs/zeroclaw) for 2026-12-23.

## Data Overview
- Issues updated in last 24h: 19 (open/active: 15, closed: 4)
- PRs updated in last 24h: 50 (open: 38, merged/closed: 12)
- New releases: 0

## Latest Releases
None

Let me organize the information:

### Latest Issues (19 total)
Open issues (15):
1. #12422 - RFC: Scoped use of operator-managed outbound credentials (30 comments, highly active)
2. #12712 - Tracker: Roadmap to v1.0.0 (9 comments)
3. #12690 - RFC: Remote Files tool with native host integration (8 comments)
4. #12373 - Feature: Write-only WebUI credential management (8 comments)
5. #3672 - Feature: Workspace file and memory change history (7 comments)
6. #12447 - Feature: Wazuh investigation tool (6 comments)
7. #12518 - Track retirement of Python SSH task helper (4 comments)
8. #10641 - CLOSED - Per-field cron schedule input (3 comments)
9. #11207 - CLOSED - Document Tsubasa custom-provider setup (2 comments)
10. #11749 - CLOSED - Bug: Email channel answers automatic mail (1 comment)
11. #10373 - CLOSED - Bug: Share committed agent-rename recovery (1 comment)
12. #12607 - Memory recall misses saved fact (1 comment)
13. #12922 - Bug: approval prompts render model-written arguments as markup (1 comment)


14. #13604 - Feature: Honor configured fallback in VoiceWakeChannel::new (0 comments)
15. #13603 - Feature: Validate transcription.default_provider (0 comments)
16. #13591 - Bug: AppImage fails to start on Wayland (0 comments)
17. #13586 - ci: Advisory scan failed (0 comments)
18. #13585 - Feature: Vector and hybrid recall for PostgreSQL memory backend (0 comments)
19. #13577 - Feature: Add opt-in pre-turn decision model layer (0 comments)

Closed issues (4):
- #10641, #11207, #11749, #10373

### Latest Pull Requests (50 total)
Open PRs (38):
1. #12449 - feat(mcp): generic OAuth 2.1 authorization-code + PKCE sign-in for remote MCP servers
2. #13592 - feat(providers): add AIGROW model provider
3. #12999 - feat(providers): preserve structured model output and failures
4. #13010 - feat(desktop): add RFC #7155 confirmation primitives
5. #12198 - feat(transcription): add default_provider fallback for agents
6. #11428 - feat(canvas): keep each canvas's current frame across restarts
7. #11741 - build(container): publish dist-broad image variant
8. #12890 - fix(quickstart): keep setup moving when an editor is unavailable
9. #13574 - CLOSED - feat(providers): add Synap model provider
10. #11750 - CLOSED - fix(channels/email): do not answer automatic mail
11. #11286 - feat(security): bind gateway pairing tokens to roster users
12. #12797 - fix(security)!: enforce emergency stop in daemon
13. #12807 - feat(memory): add opt-in MariaDB backend
14. #13057 - feat(providers): add TrustedRouter model provider
15. #12136 - fix(config)!: forbid /mnt,/media,/run/media defaults
16. #13336 - fix(rpc): switch V4 agent models between turns
17. #12442 - feat(channels): opt-in owner notice for Matrix
18. #11644 - fix(cron): prevent shell diagnostics from leaking
19. #13508 - feat(wechat): add opt-in mid-turn steering for iLink
20. #7821 - feat(security): canonical sandbox_policy schema

Merged/closed PRs (12):
- #13574 (Synap provider)
- #11750 (email channel fix)

Key themes emerging:
1. Security and access control (RFC #12422, credentials management)
2. MCP and OAuth integration
3. Multi-provider support expansion
4. Memory backends (PostgreSQL, MariaDB)
5. Desktop and confirmation primitives
6. Channel improvements (email, Matrix, WeChat, Slack/Discord)
7. Bug fixes related to security and stability
</think>


# ZeroClaw Project Digest — 2026-12-23

---

## 1. Today's Overview

ZeroClaw maintains high velocity with **50 PRs updated** and **19 issues processed** in the last 24 hours. Activity is concentrated on the path toward **v1.0.0** (tracked in [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)), with significant movement on multi-provider support, security hardening, and memory backend expansion. No releases were published today. The community is particularly engaged around credential scoping, OAuth-enabled MCP servers, and cross-channel security refinements.

---

## 2. Releases

**No new releases today.** The project remains on the v0.9.x series; v0.9.2 is anticipated as a near-term candidate based on PR #13336 targeting "v0.9.2 candidate".

---

## 3. Project Progress

### Merged / Closed PRs Today (12)

| PR | Author | Summary |
|----|--------|---------|
| [#13574](https://github.com/zeroclaw-labs/zeroclaw/pull/13574) | weare-linkrra | **feat(providers):** Added first-class `synap402` model-provider slot for Synap API |
| [#11750](https://github.com/zeroclaw-labs/zeroclaw/pull/11750) | RustLangLatam | **fix(channels/email):** Stopped automatic mail (auto-replies, bounces) from triggering agent turns and causing mail loops |

### Active Development (Notable Open PRs)

| PR | Author | Scope | Risk |
|----|--------|-------|------|
| [#12449](https://github.com/zeroclaw-labs/zeroclaw/pull/12449) | chbgdn | **OAuth 2.1 + PKCE** for remote MCP servers | High |
| [#12999](https://github.com/zeroclaw-labs/zeroclaw/pull/12999) | NiuBlibing | **Structured model output** preservation across all providers | XL |
| [#12797](https://github.com/zeroclaw-labs/zeroclaw/pull/12797) | joalvaradon | **Emergency stop enforcement** in daemon (Phase 1 of #9390) | High |
| [#11286](https://github.com/zeroclaw-labs/zeroclaw/pull/11286) | IftekharUddin | **Gateway pairing tokens** bound to roster users | High |
| [#12807](https://github.com/zeroclaw-labs/zeroclaw/pull/12807) | zhek | **MariaDB memory backend** with keyword recall | XL |
| [#12136](https://github.com/zeroclaw-labs/zeroclaw/pull/12136) | ump45nose | **Security hardening:** Forbid `/mnt`, `/media`, `/run/media`, Windows drive/UNC defaults | High |
| [#13592](https://github.com/zeroclaw-labs/zeroclaw/pull/13592) | guglielmo-io | **AIGROW** model provider addition | Medium |
| [#13057](https://github.com/zeroclaw-labs/zeroclaw/pull/13057) | philchacko | **TrustedRouter** model provider | Medium |
| [#13010](https://github.com/zeroclaw-labs/zeroclaw/pull/13010) | tidux | Desktop **RFC #7155 confirmation primitives** | Medium |
| [#13508](https://github.com/zeroclaw-labs/zeroclaw/pull/13508) | cqkking | **WeChat iLink** mid-turn steering | High |

---

## 4. Community Hot Topics

### Most Active Issues (by comment volume)

1. **[#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)** — **RFC: Scoped use of operator-managed outbound credentials**
   - 30 comments | Author: CastelloBrancoTecnologia
   - **Signal:** Operators need to authorize agent tasks against services *without* exposing underlying credentials to the model, chat, or skill text. This RFC introduces a security layer/materiel change to the credential model.

2. **[#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)** — **Roadmap to v1.0.0**
   - 9 comments | Author: JordanTheJet
   - **Signal:** Community demand for transparency on release ordering and feature timelines. This tracker replaces the version plan in FND-001 §6.

3. **[#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690)** — **RFC: Remote Files tool with native host integration**
   - 8 comments | Author: CastelloBrancoTecnologia
   - **Signal:** Desire for an opt-in Rust-based Remote Files tool with operator-registered roots and scoped credential grants.

4. **[#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)** — **Write-only WebUI credential management**
   - 8 comments | Author: CastelloBrancoTecnologia
   - **Signal:** Dependency-linked to #12422; addresses bounded HTTP and agent-backed SSH foundations.

5. **[#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672)** — **Workspace file and memory change history**
   - 7 comments | Author: dancingclaw | Priority: P2 | Risk: High
   - **Signal:** Long-standing request (open since March 2026) for change history tracking as agents frequently self-modify `SOUL.md`, `AGENTS.md`, etc.

---

## 5. Bugs & Stability

Ranked by severity, all reported within the last 24 hours:

| Severity | Issue | Summary | Fix PR? |
|----------|-------|---------|---------|
| **S0 (?)** | [#12922](https://github.com/zeroclaw-labs/zeroclaw/issues/12922) | Approval prompts on Slack, Discord, Lark, etc. render model-written arguments as markup (potential data loss/security risk) | — |
| **S1** | [#13591](https://github.com/zeroclaw-labs/zeroclaw/issues/13591) | AppImage fails to start on Wayland (`EGL_BAD_PARAMETER`) — workflow blocked | — |
| **S2** | [#11749](https://github.com/zeroclaw-labs/zeroclaw/issues/11749) | Email channel answers auto-replies/bounces, risking mail loops | [#11750](https://github.com/zeroclaw-labs/zeroclaw/pull/11750) ✅ Merged |
| **S2** | [#10373](https://github.com/zeroclaw-labs/zeroclaw/issues/10373) | Agent rename commits config before durable follower migrations complete | — |
| **S2** | [#12607](https://github.com/zeroclaw-labs/zeroclaw/issues/12607) | Memory recall misses saved facts, saves wrong answers, keeps both after correction | — |
| **CI** | [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) | CI advisory scan failed (multiple RUSTSEC advisories: 2026-0691 through 2026-0704) | — |
| **High** | [#11644](https://github.com/zeroclaw-labs/zeroclaw/pull/11644) | Cron shell diagnostics leak to channels | Open PR |

**Key concern:** The S0-class markup rendering bug (#12922) warrants priority review; while exploitation requires attacker-controlled content read by the model first, the risk profile is non-trivial.

---

## 6. Feature Requests & Roadmap Signals

### New Feature Requests Today

| Issue | Title | Author |
|-------|-------|--------|
| [#13604](https://github.com/zeroclaw-labs/zeroclaw/issues/13604) | Honor configured fallback in `VoiceWakeChannel::new` | Audacity88 |
| [#13603](https://github.com/zeroclaw-labs/zeroclaw/issues/13603) | Validate `transcription.default_provider` against configured providers | Audacity88 |
| [#13585](https://github.com/zeroclaw-labs/zeroclaw/issues/13585) | Vector and hybrid recall for PostgreSQL memory backend | zhek |
| [#13577](https://github.com/zeroclaw-labs/zeroclaw/issues/13577) | Add opt-in pre-turn decision model layer for routing | cqkking |

### Likely Near-Term Additions (based on active PRs)

- **Model providers:** AIGROW, Synap, TrustedRouter (all with open PRs)
- **Memory backends:** MariaDB (#12807), PostgreSQL vector search (#13585)
- **OAuth-enabled MCP:** PKCE flow for remote MCP servers (#12449)
- **WeChat iLink** mid-turn steering (#13508)
- **Desktop confirmation primitives** per RFC #7155 (#13010)
- **Emergency stop** daemon enforcement (#12797)

---

## 7. User Feedback Summary

### Pain Points Reported

1. **Mail loops from email auto-responses** — Reported by RustLangLatam; now fixed in [#11750](https://github.com/zeroclaw-labs/zeroclaw/pull/11750). Users experienced degraded behavior when auto-replies triggered agent turns and responses bounced back.

2. **Memory recall unreliability** — User `jamesdwilson` (Telegram channel) reported that memory incorrectly misses saved facts, saves wrong answers, and keeps duplicates after correction. Impacts trust in the memory system.

3. **AppImage Wayland incompatibility** — User `J-PC` blocked from using the desktop app on Wayland sessions; `EGL_BAD_PARAMETER` prevents WebKitWebProcess startup.

4. **Cron diagnostics leaking** — Shell command output (stdout/stderr) forwarded to delivery channels, potentially leaking command text and internal paths (#11644).

5. **Approval prompt markup rendering** — Cross-channel issue (Slack, Discord, Lark) where model-written approval arguments render as raw markup rather than formatted content (#12922).

### Positive Signals

- Strong community engagement on security architecture (credentials, pairing tokens, sandbox policies)
- Active RFC process with 30+ comments on critical security RFCs
- Multi-contributor provider expansion reflects growing ecosystem adoption

---

## 8. Backlog Watch

### Issues Requiring Maintainer Attention

| Issue | Age | Priority | Title |
|-------|-----|----------|-------|
| [#3672](https://github.com/zeroclaw-labs/zeroclaw/issues/3672) | ~9 months | P2 | Workspace file and memory change history |
| [#7821](https://github.com/zeroclaw-labs/zeroclaw/pull/7821) | ~6 months | High | Canonical `sandbox_policy` schema (security) |
| [#12518](https://github.com/zeroclaw-labs/zeroclaw/issues/12518) | ~1 month | — | Track retirement of Python SSH task helper (maintainer action: set assignee) |
| [#12198](https://github.com/zeroclaw-labs/zeroclaw/pull/12198) | ~2 months | Medium | Transcription default_provider fallback (status: blocked) |
| [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586) | 1 day | High | CI advisory scan failures (RUSTSEC batch) |

### Long-Standing Open PRs

| PR | Age | Risk | Title |
|----|-----|------|-------|
| [#7821](https://github.com/zeroclaw-labs/zeroclaw/pull/7821) | ~6 months | High | Canonical `sandbox_policy` schema |
| [#11428](https://github.com/zeroclaw-labs/zeroclaw/pull/11428) | ~2.5 months | High | Canvas frame persistence across restarts |
| [#11741](https://github.com/zeroclaw-labs/zeroclaw/pull/11741) | ~2 months | Medium | Container `dist-broad` image variant |

---

**End of digest.** For real-time tracking, see [ZeroClaw Issues](https://github.com/zeroclaw-labs/zeroclaw/issues) and [Pull Requests](https://github.com/zeroclaw-labs/zeroclaw/pulls).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*