# OpenClaw Ecosystem Digest 2026-12-12

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-12 11:57 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

<think>The user wants me to generate a structured project digest for OpenClaw based on the provided GitHub data. Let me analyze the data and create a comprehensive digest following the 8 sections requested.

Let me organize my analysis:

**Data Overview:**
- Issues updated in last 24h: 500 (open/active: 385, closed: 115)
- PRs updated in last 24h: 500 (open: 326, merged/closed: 174)
- New releases: 3

**Latest Releases:**
1. v2026.12.10 - Chat with GPT-6.3 Astra, bundled Codex runtime recognition
2. v2026.12.12-beta.1 - Knowledge from Notion pages, Google AI Ultra subscribers
3. v2026.12.9 - Historical release with 2,752 commits

**Top Issues by comment count:**
1. #160959 - Gateway blocks for minutes while capturing large external plugins (92 comments, P0)
2. #91588 - Gateway Memory Leak (43 comments, P0)
3. #159662 - prepared-model-catalog.worker.js memory leak (31 comments, P2)
4. #187900 - doctor hangs indefinitely on Linux (29 comments, P1)
5. #181662 - npm update keeps Gateway stopped ~19 min (22 comments, P2)
6. #78308 - Channel-mediated approval for MCP tool calls (20 comments)
7. #155563 - service-child relay/anchor retained after agent turn (18 comments, P1)
8. #196512 - Matrix E2EE crypto stores refused (15 comments, P1)
9. #182476 - Windows update repair fails (15 comments, P1)
10. #144809 - claude-cli turns lose generated reply (15 comments, P1)

**Top PRs:**
Looking at the PRs, many are small fixes around:


- PostgreSQL subagent handling (#218875)
- iOS chat resume (#219255)
- Web UI performance (#219256)
- Media attachment handling (#219258)
- Slack thread handling (#219169)
- ACP permission routing (#219042)
- Gateway sidebar management (#219239)
- CLI timezone validation (#219253)
- Dreaming removal (#215381)
- Swarm result preservation (#219216)
- WhatsApp group context (#217712)
- Various other UI and performance fixes

Now I'll structure this into the digest format.
</think>


# OpenClaw Project Digest — 2026-12-12

---

## 1. Today's Overview

OpenClaw demonstrates vigorous development activity with 500 Issues and 500 PRs updated in the last 24 hours, indicating an extremely fast-paced project. Three releases shipped (v2026.12.9, v2026.12.10, v2026.12.12-beta.1), with the latest beta introducing Notion learning capabilities and Google AI Ultra integration. The community merged/closed 174 PRs while 326 remain open. Critical stability concerns persist—multiple P0/P1 issues involve memory leaks, crash loops, and platform-specific regressions on Windows and macOS that collectively represent hundreds of affected users.

---

## 2. Releases

### v2026.12.12-beta.1 (Latest Beta)
**Highlights:**
- **Knowledge from Notion:** New "Learn from Notion" scribe enables the Knowledge system to learn from Notion pages ([#214877](https://github.com/openclaw/openclaw/issues/214877), related #206845). Thanks @gisk0, @jalehman, @chapati23.
- **Google AI Ultra Integration:** Gemini web search now available without a separate API key for Google AI Ultra subscribers.

### v2026.12.10
**Highlights:**
- **GPT-6.3 Astra Support:** Bundled Codex runtime now recognizes GPT-6.3 Astra, eliminating "needs a newer Codex" errors ([#218618](https://github.com/openclaw/openclaw/issues/218618)). Thanks @VictorSesma and @daniel-lxs.
- **Extended Reasoning:** GPT-6.3 Astra can now maintain reasoning across tool calls.

### v2026.12.9
- **Historical release** with 2,752 commits, 1,745 pull requests, 201 credited accounts.
- Full release notes available in documentation.

---

## 3. Project Progress

### Merged/Closed PRs (174 total in last 24h)

**Key fixes landed:**

| PR | Description | Impact |
|----|-------------|--------|
| [#219216](https://github.com/openclaw/openclaw/pull/219216) | Preserve Swarm structured results across Gateway restarts | Session state |
| [#219187](https://github.com/openclaw/openclaw/pull/219187) | Start a goal from a pasted-text card | UX friction |

**Significant contributions in progress (open PRs with maintainer attention):**

| PR | Description | Risk |
|----|-------------|------|
| [#218875](https://github.com/openclaw/openclaw/pull/218875) | Save subagent results in long PostgreSQL chats without crashing | Session state |
| [#219258](https://github.com/openclaw/openclaw/pull/219258) | Keep Gateway responsive while chat attachments are saved | Crash-loop |
| [#219042](https://github.com/openclaw/openclaw/pull/219042) | Route classic ACP permission requests through approval broker | Security, compatibility |
| [#217712](https://github.com/openclaw/openclaw/pull/217712) | Persist admitted group context for WhatsApp deferred followups | Session state |
| [#218504](https://github.com/openclaw/openclaw/pull/218504) | Keep ACP conversations alive when client supplies session key | Session state |
| [#218452](https://github.com/openclaw/openclaw/pull/218452) | Let selected workers keep tools outside requester's allowlist | Security, session state |
| [#215381](https://github.com/openclaw/openclaw/pull/215381) | Remove Dreaming from stock OpenClaw | Other (refactor) |

---

## 4. Community Hot Topics

### Most Active Issues (by comment count)

**#160959** — Gateway blocks for minutes while capturing large external plugins (92 comments)
- **Severity:** P0, diamond lobster
- **Summary:** Since plugin generation capture landed in 2026.9.6, Gateways with large external/workspace plugins block their event loop for minutes at startup and runtime republish events.
- **URL:** https://github.com/openclaw/openclaw/issues/160959
- **Signal:** Performance regression affecting all users with plugin dependencies

**#91588** — Critical Gateway Memory Leak (43 comments)
- **Severity:** P0, silver shellfish
- **Summary:** RSS grows from 350MB to 15.5GB over 2-3 days, causing repeated OOM crashes and `launchd-handoff` restart cycles.
- **URL:** https://github.com/openclaw/openclaw/issues/91588
- **Signal:** Long-running Gateway instances become unstable

**#159662** — prepared-model-catalog.worker.js unbounded memory leak (31 comments)
- **Severity:** P2, silver shellfish
- **Summary:** Worker thread leaks ~4-5 GB/hour independent of workload, provider, or plugin configuration.
- **URL:** https://github.com/openclaw/openclaw/issues/159662
- **Signal:** Resource exhaustion on all platforms

**#78308** — Channel-mediated approval for MCP tool calls (20 comments)
- **Feature Request**
- **Summary:** Extend `/approve <id>` approval pipeline to MCP servers for consent envelope on mutations.
- **URL:** https://github.com/openclaw/openclaw/issues/78308
- **Signal:** Security-conscious operators want MCP tool governance

**#210901** (CLOSED) — Curated-memory writes recorded untrusted for non-owner turns (9 comments)
- **Summary:** Scheduled jobs and non-owner principals cannot write trusted MEMORY.md/USER.md.
- **URL:** https://github.com/openclaw/openclaw/issues/210901
- **Signal:** Multi-user and automation use cases hindered

---

## 5. Bugs & Stability

### P0 — Critical (Crash-loop / Data Loss)

| Issue | Title | Platform | Fix PR? |
|-------|-------|----------|---------|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) | Gateway blocks minutes during plugin capture (2026.9.6 regression) | All | No |
| [#91588](https://github.com/openclaw/openclaw/issues/91588) | Memory leak: 350MB → 15.5GB over days, OOM crashes | All | No |

### P1 — High (Crash-loop / Session State / Security)

| Issue | Title | Platform | Fix PR? |
|-------|-------|----------|---------|
| [#187900](https://github.com/openclaw/openclaw/issues/187900) | `doctor` hangs indefinitely on Linux startup | Linux | No |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | `npm update` keeps Gateway stopped ~19 min during activating | Ubuntu | No |
| [#155563](https://github.com/openclaw/openclaw/issues/155563) | Service-child relay/anchor retained after agent turn | All | No |
| [#196512](https://github.com/openclaw/openclaw/issues/196512) | Matrix reload/stop leaves E2EE crypto stores refused | All | No |
| [#182476](https://github.com/openclaw/openclaw/issues/182476) | Windows update repair fails with OPENCLAW_STATE_LEASE_LOST | Windows | No |
| [#144809](https://github.com/openclaw/openclaw/issues/144809) | claude-cli long turns lose entire generated reply | Ubuntu, macOS | No |
| [#181120](https://github.com/openclaw/openclaw/issues/181120) | macOS Gateway stops responding with main thread blocked | macOS | No |
| [#166894](https://github.com/openclaw/openclaw/issues/166894) | Gateway restart hangs 30+ min on Windows multi-agent | Windows | No |
| [#157255](https://github.com/openclaw/openclaw/issues/157255) | Turn claim not released after lane timeout (90+ min wedge) | All | No |
| [#211784](https://github.com/openclaw/openclaw/issues/211784) | Cold transcript selection takes 5-130s per pass (SQL only) | All | No |
| [#209705](https://github.com/openclaw/openclaw/issues/209705) | Update to 2026.11.12 times out on Windows (60 min budget exceeded) | Windows | No |
| [#132303](https://github.com/openclaw/openclaw/issues/132303) | `tools.deny` not enforced for claude-cli backend (security) | All | No |
| [#133296](https://github.com/openclaw/openclaw/issues/133296) | Secrets apply routes shared auth-profile refs to agent store | All | No |

### Platform-Specific Concerns

**Windows:** 4 critical issues—update repair failures, restart hangs, plugin capture slowness
**macOS:** 2 issues—MessagePort blocking, Git revision mismatch after reinstall
**Linux:** 1 issue—doctor hangs, SQLite write transaction holds

---

## 6. Feature Requests & Roadmap Signals

### High-Engagement Feature Requests

**#78308** — Channel-mediated approval for MCP tool calls
- Users want unified consent envelope for MCP mutations (email, vault writes)
- 20 comments, security-tagged
- URL: https://github.com/openclaw/openclaw/issues/78308

**#209231** — Multi-PR behavior never documented
- PR review and Docs Agent each see one slice; behavior drifts undocumented
- 11 comments, P3
- URL: https://github.com/openclaw/openclaw/issues/209231

**#212013** — Gateway setting for notification routing
- Separate upkeep agent from default traffic owner
- 6 comments
- URL: https://github.com/openclaw/openclaw/issues/212013

**#209747** (CLOSED) — Per-MCP server taint control
- Let operators mark self-run servers as non-tainting
- URL: https://github.com/openclaw/openclaw/issues/209747

### Predicted Next-Version Candidates

Based on PR readiness and community demand:
1. **ACP permission routing** ([#219042](https://github.com/openclaw/openclaw/pull/219042)) — Security improvement, ready for review
2. **Worker tool allowlist extension** ([#218452](https://github.com/openclaw/openclaw/pull/218452)) — Enables coordinator/worker delegation patterns
3. **PostgreSQL subagent crash fix** ([#218875](https://github.com/openclaw/openclaw/pull/218875)) — Stability critical for heavy users
4. **Live Diagnostics for stuck/slow chats** ([#218595](https://github.com/openclaw/openclaw/pull/218595)) — Operational visibility improvement

---

## 7. User Feedback Summary

### Persistent Pain Points

**Memory & Resource Exhaustion:**
Users report Gateways becoming unusable after 2-3 days of normal use due to memory leaks ([#91588](https://github.com/openclaw/openclaw/issues/91588), [#159662](https://github.com/openclaw/openclaw/issues/159662)). Heavy plugin users experience multi-minute startup blocks ([#160959](https://github.com/openclaw/openclaw/issues/160959)).

**Platform Instability:**
Windows users face update timeouts, repair failures, and restart hangs. Linux users report `doctor` command hangs. macOS users experience Gateway unresponsiveness and Git state mismatches after reinstalls.

**Multi-Agent & Automation Challenges:**
- Scheduled cron jobs cannot execute exec calls ([#162196](https://github.com/openclaw/openclaw/issues/162196))
- Non-owner principals cannot write trusted curated memory ([#210901](https://github.com/openclaw/openclaw/issues/210901))
- SQLite store cap of 64 breaks gateways with ~64+ agents ([#162497](https://github.com/openclaw/openclaw/issues/162497))

**Security Concerns:**
- `tools.deny` silently ignored for claude-cli backend ([#132303](https://github.com/openclaw/openclaw/issues/132303))
- Secrets apply routes shared profiles to wrong store ([#133296](https://github.com/openclaw/openclaw/issues/133296))
- Mattermost slash commands expose reusable tokens (CVSS 7.6/8.6) ([#65624](https://github.com/openclaw/openclaw/issues/65624))

### Positive Signals

Users are actively contributing fixes (especially @daniel-lxs with 6+ PRs today), Notion integration received enthusiastic response, and the Knowledge system redesign (removing Dreaming) addresses a known inefficiency.

---

## 8. Backlog Watch

### Long-Unanswered Critical Issues

| Issue | Age | Comments | Status | URL |
|-------|-----|----------|--------|-----|
| #91588 Memory Leak | ~6 months | 43 | No fix PR | [Link](https://github.com/openclaw/openclaw/issues/91588) |
| #160959 Plugin capture regression | ~3 months | 92 | No fix PR | [Link](https://github.com/openclaw/openclaw/issues/160959) |
| #159662 Worker memory leak | ~2.5 months | 31 | No fix PR | [Link](https://github.com/openclaw/openclaw/issues/159662) |
| #65624 Mattermost token exposure | ~8 months | 9 | Security review pending | [Link](https://github.com/openclaw/openclaw/issues/65624) |
| #46786 tools.elevated breaks exec routing | ~9 months | 9 | Security review pending | [Link](https://github.com/openclaw/openclaw/issues/46786) |
| #162636 Shutdown never completes | ~2.5 months | 7 | Stale, no fix PR | [Link](https://github.com/openclaw/openclaw/issues/162636) |

### Issues Needing Product Decisions

| Issue | Summary | URL |
|-------|---------|-----|
| #78308 | MCP tool approval envelope | [Link](https://github.com/openclaw/openclaw/issues/78308) |
| #209747 | MCP server taint control (closed, implementation pending) | [Link](https://github.com/openclaw/openclaw/issues/209747) |
| #210901 | Trusted memory for non-owner turns (closed, implementation pending) | [Link](https://github.com/openclaw/openclaw/issues/210901) |

---

*Digest generated from OpenClaw GitHub data on 2026-12-12. All issue/PR links reference https://github.com/openclaw/openclaw.*

---

## Cross-Ecosystem Comparison

<think>The user wants me to generate a cross-project comparison report based on the individual project digests I've created. Let me analyze all four projects together and create a comprehensive cross-project comparison report.

Let me organize the key data points from each project:

**OpenClaw:**
- 500 issues + 500 PRs updated in 24h (highest activity by far)
- 3 releases in last 24h
- 326 open PRs, 174 merged/closed
- 385 active issues
- Multiple P0/P1 bugs (memory leaks, gateway crashes, platform-specific issues)
- Strong community engagement (many high-comment issues)
- Technical focus: Gateway architecture, multi-agent, MCP, platform integrations (WhatsApp, Slack, Matrix)

**Hermes Agent:**
- 50 issues + 50 PRs updated in 24h
- 1 canary release
- Desktop redesign causing regressions
- 4 PRs merged/closed
- Focus on desktop UI, platform adapters (Telegram, Slack), compression, agent orchestration
- Active community tracking bugs (desktop redesign tracker)

**IronClaw:**
- No activity in last 24h

**QwenPaw:**
- 11 issues + 10 PRs updated in 24h
- No releases
- 0 merged PRs (all still open)
- Focus on CLI, WebSocket, IPv6, MCP, provider integrations (STRATA, OpenAI)
- More targeted, focused feature additions
- Some critical bugs (message delivery retry storms, workspace startup failures)

**ZeroClaw:**
- 29 issues + 50 PRs updated in 24h
- No releases
- Multiple high-priority security fixes (credential redaction, PIN masking)
- V5 model registry migration in progress
- Focus on security, multi-agent, memory systems, SOPs, credential management
- Strong RFC process, ADR tracking


- 
Now I can structure the cross-project analysis. OpenClaw dominates in volume and speed, while Hermes Agent concentrates on desktop experience refinement. ZeroClaw's emphasis on security hardening and architectural migration sets it apart from QwenPaw's targeted feature development. IronClaw appears dormant with no recent engagement. I'll organize this into a comparative report highlighting how each project addresses different needs—scalability, user interface, security posture, and specialized capabilities.
</think>


# Cross-Project Ecosystem Comparison Report — 2026-12-12

---

## 1. Ecosystem Overview

The personal AI assistant and agent open-source ecosystem is experiencing vigorous, multi-vector growth. Projects are diverging in architectural focus while converging on shared infrastructure needs: reliable memory consolidation, multi-provider model routing, credential security, and platform adapter resilience. OpenClaw operates at the ecosystem's leading edge by volume, shipping new releases within hours of changes, while Hermes Agent invests in UI/UX maturity and ZeroClaw pursues architectural depth through the V5 model registry. QwenPaw demonstrates disciplined, targeted iteration with strong first-time contributor engagement. IronClaw shows no recent activity, raising questions about its maintenance status. Across all active projects, community feedback signals that **silent failures, memory leaks, and credential exposure** are the dominant pain points—reflecting a user base rapidly deploying these tools into production environments.

---

## 2. Activity Comparison

| Project | Issues Updated (24h) | PRs Updated (24h) | Open → Merged Split | Releases (24h) | Community Signal | Health Tier |
|---------|---------------------|-------------------|---------------------|----------------|------------------|-------------|
| **OpenClaw** | 500 | 500 | 326 open / 174 merged | 3 (v2026.12.9, .10, .12-beta.1) | 10+ high-comment issues | 🚀 Rapid Iteration |
| **Hermes Agent** | 50 | 50 | 47 open / 3 merged | 1 (canary v1.0.2) | Desktop redesign tracker active | 🔄 Active Polish |
| **ZeroClaw** | 29 | 50 | ~47 open / 3 merged | 0 | V5 registry migration, security fixes | 🔄 Active Polish |
| **QwenPaw** | 11 | 10 | 10 open / 0 merged | 0 | First-time contributors active | 📈 Growing |
| **IronClaw** | 0 | 0 | — | 0 | No activity | ⚠️ Dormant |

**Observations:**
- OpenClaw's activity volume is **10× the next most active project**, indicating either a much larger community or automated bot activity inflating counts. Both are plausible; the ratio warrants verification.
- ZeroClaw achieves a **1.7:1 PR-to-issue ratio**, the highest proportionality, suggesting a PR-driven development model rather than issue-driven.
- QwenPaw has **0 merged PRs today**, indicating a review bottleneck rather than inactivity—10 PRs were submitted but none completed their review cycle.

---

## 3. OpenClaw's Position

### Advantages vs. Peers

| Dimension | OpenClaw | vs. Hermes | vs. ZeroClaw | vs. QwenPaw |
|-----------|----------|------------|--------------|-------------|
| **Release Velocity** | 3 releases/24h | 1 canary release | 0 releases | 0 releases |
| **Platform Breadth** | WhatsApp, Slack, Matrix, Mattermost, iOS, Android, Web | Desktop-first, Telegram, Slack | WebUI, daemon CLI | CLI, WebSocket, Console |
| **Community Engagement** | 92-comment issue (#160959) | 13-comment redesign tracker | 15-comment memory tracker | 3-comment max |
| **Feature Scope** | Full-stack: gateway, MCP, multi-agent, memory, voice, plugins | Desktop UX, agent compression, voice | Security hardening, V5 registry, SOPs | Focused: CLI, providers, session storage |
| **Architecture** | Gateway-centric with plugin system | Desktop-daemon split | Daemon-first with WebUI | API-driven, Console frontend |

### Technical Approach Differences

OpenClaw's **gateway-centric architecture** prioritizes horizontal scalability and multi-channel message routing, making it suitable for operators managing hundreds of concurrent agents across messaging platforms. Hermes Agent's **desktop-first design** prioritizes interactive developer experience, treating the daemon as a backend to a rich client. ZeroClaw's **daemon-first model** with WebUI treats the interface as optional, emphasizing programmatic access and ADR-tracked architectural decisions. QwenPaw's **API-driven design** positions it as infrastructure for building custom frontends rather than a consumer product.

### Community Size Comparison

OpenClaw's active issue/PR volume (500/day) suggests a **10× larger active contributor base** than Hermes Agent (50/day) or ZeroClaw (50/day). QwenPaw's 11 issues/day represents a smaller but highly engaged community. IronClaw's absence of activity indicates it is either archived, heavily automated, or effectively abandoned.

---

## 4. Shared Technical Focus Areas

The following requirements are emerging across **multiple projects simultaneously**, indicating ecosystem-wide maturation needs:

### 4.1 Memory Consolidation Systems

| Project | Status | Issue |
|---------|--------|-------|
| OpenClaw | Multiple memory leaks (P0/P1) | #91588, #159662 |
| Hermes Agent | Compression silently skipped, background subagent replies mishandled | #168523, #168367 |
| ZeroClaw | Per-turn memory injection fails without embedder | #13267 |
| QwenPaw | No direct memory system; session storage pluggability in progress | #9154 |

**Implication:** Every project with a memory layer is struggling with the same core problem—consolidation correctness, injection timing, and edge cases (no embedder, short messages, background subagents). This represents a **shared engineering challenge** where cross-project collaboration or shared libraries could accelerate resolution.

### 4.2 Credential Security & Error Handling

| Project | Initiative | PR |
|---------|------------|-----|
| OpenClaw | `tools.deny` not enforced for claude-cli backend | #132303 |
| ZeroClaw | Redact Telegram bot tokens, WeCom/DingTalk/webhook secrets from errors | #13288, #13289 |
| ZeroClaw | PIN masking in provider requests | #13287 |
| QwenPaw | MCP error masking hides 4xx responses | #8875 (closed) |

**Implication:** Security hardening is a **cross-cutting concern** appearing in every project's active work. The pattern—redacting credentials from logs and errors, enforcing permission boundaries—is universal.

### 4.3 Platform Adapter Resilience

| Project | Issue | Channel |
|---------|-------|---------|
| OpenClaw | Gateway blocks during plugin capture (2026.9.6 regression) | All channels |
| Hermes Agent | Plugin-loaded platform reconcile retires live adapter before building replacement | Telegram, Slack |
| Hermes Agent | Hot reconcile drops unmentioned thread replies | Slack |
| OpenClaw | Channel-mediated approval for MCP tool calls | MCP |

**Implication:** Platform adapters (Slack, Telegram, WhatsApp, Matrix) are the most fragile components across the ecosystem. Each platform has distinct behavior under error, reconnect, and hot-reload scenarios that require **platform-specific regression suites**.

### 4.4 Live Model Switching & Provider Abstraction

| Project | Initiative | PR |
|---------|------------|-----|
| ZeroClaw | V5 model registry migration (decouples connections from models) | #13283 |
| ZeroClaw | Switch agent model between turns without daemon reload | #13290 |
| Hermes Agent | Dashboard shows each GPU separately | #168674 |
| OpenClaw | GPT-6.3 Astra bundled Codex recognition | Released v2026.12.10 |

**Implication:** The model provider abstraction layer is a **near-universal architectural need**. Projects are converging on the requirement to bind models to providers, enable runtime switching, and handle provider-specific error codes (400s for context overflow, 404s for device auth).

---

## 5. Differentiation Analysis

### Architectural Philosophy

| Project | Core Paradigm | Strength | Weakness |
|---------|--------------|----------|----------|
| **OpenClaw** | Gateway-as-hub | Multi-channel, horizontal scale | Complexity, regression surface |
| **Hermes Agent** | Desktop-centric | Developer UX, rich client | Tied to desktop, slower core development |
| **ZeroClaw** | ADR-driven daemon | Architectural rigor, security | Slow feature velocity, dense design docs |
| **QwenPaw** | API-first | Extensibility, custom frontends | Requires integration work, no consumer UI |

### Target User Profiles

| Project | Primary User | Secondary User |
|---------|-------------|----------------|
| **OpenClaw** | Power operators managing multi-agent deployments | Developers building on the plugin system |
| **Hermes Agent** | Developers using desktop client daily | Teams requiring desktop sharing/session persistence |
| **ZeroClaw** | Security-conscious enterprise operators | Teams needing ADR-tracked architectural decisions |
| **QwenPaw** | Developers building custom AI interfaces | Teams with existing infrastructure wanting API integration |

### Feature Focus Vectors

| Focus Area | OpenClaw | Hermes | ZeroClaw | QwenPaw |
|------------|:--------:|:------:|:--------:|:-------:|
| Multi-channel messaging | ●●●● | ●● | ● | — |
| Desktop/rich client | ●● | ●●●● | ●● | — |
| Security hardening | ●● | ● | ●●●● | ●● |
| Memory systems | ●● | ●● | ●●● | ● |
| MCP/plugin architecture | ●●●● | ●● | ●● | ● |
| CLI developer tools | ●● | ●● | ●●● | ●●●● |
| Architecture ADRs | — | — | ●●●● | — |

---

## 6. Community Momentum & Maturity

### Activity Tiers

**Tier 1 — Rapid Iteration (OpenClaw)**
OpenClaw is operating at **startup velocity**: multiple daily releases, hundreds of issues/PRs per day, and a community that actively debates architecture in issue comments. The 92-comment thread on #160959 demonstrates deep technical engagement. However, this velocity comes with **regression risk**—multiple P0 bugs (memory leaks, gateway crashes) are unresolved despite months of discussion, suggesting the team is prioritizing new features over stability hardening.

**Tier 2 — Active Polish (Hermes Agent, ZeroClaw)**
Both projects are in a **consolidation phase**: shipping major features (desktop redesign, V5 model registry) and triaging regressions. Hermes Agent's desktop redesign tracker (#163051) is actively maintained with 13 comments, indicating a community invested in UX quality. ZeroClaw's ADR process and security-focused PR queue (credential redaction, literal argument passing) signals architectural maturity. Neither project ships releases as frequently as OpenClaw, but their PR-to-issue ratio is healthier (more merged than opened per cycle).

**Tier 3 — Growing (QwenPaw)**
QwenPaw shows **healthy contributor growth**: 10 PRs submitted today, 0 merged, with first-time contributors (lumpen-mya, niceIrene, blackirlsama) actively engaging. The lack of merged PRs indicates a review bottleneck rather than a quality problem—the fixes look straightforward. The community is small but active on individual issues (3 comments on the top issue).

**Tier 4 — Dormant (IronClaw)**
IronClaw shows **zero activity** for the reporting period. This may indicate an archived project, a project with infrequent updates, or one that relies entirely on automation. Insufficient data to assess health.

### Maturity Signals

| Signal | OpenClaw | Hermes | ZeroClaw | QwenPaw |
|--------|:--------:|:------:|:--------:|:-------:|
| Semantic versioning | ✅ | ✅ | ✅ | ✅ |
| ADR/RFC process | Partial | — | ✅ Full | — |
| Security advisories tracked | — | — | ✅ (RUSTSEC) | — |
| Regression tracker maintained | ✅ | ✅ | — | — |
| Multiple release channels (stable/canary) | ✅ | ✅ | — | — |
| Long-unanswered critical issues | ⚠️ Yes | — | — | — |

---

## 7. Trend Signals

The following patterns emerge from cross-project community feedback, offering **actionable intelligence for AI agent developers and decision-makers:**

### 7.1 Silent Failures Are the #1 UX Killer
Every project has at least one **silent failure** story: OpenClaw's SOPs not loading (#9779), ZeroClaw's config migration dropping settings (#13292), QwenPaw's MCP client masking errors (#8875). Users tolerate noisy errors but lose trust in systems that fail silently. **Recommendation:** Every subsystem should emit explicit "initialization complete" or "component loaded" signals.

### 7.2 Platform Adapter Reliability Is the Ecosystem's Biggest Unresolved Problem
Telegram, Slack, WhatsApp, and Matrix adapters across OpenClaw and Hermes Agent are experiencing **identical failure patterns**: adapters retired mid-reconcile, teardown timeouts, hot reload inconsistencies. No project has a comprehensive platform adapter test suite. **Recommendation:** A shared platform adapter testing framework would benefit the entire ecosystem.

### 7.3 Memory Consolidation Is Architecturally Unsolved
The memory system challenges—consolidation timing, injection correctness, embedder dependencies, background subagent handling—are **universal across all four active projects**. This is not a project-specific bug but a **fundamental architectural pattern** that the ecosystem has not yet stabilized. **Recommendation:** Projects should monitor each other's approaches; the solution in one project may be applicable elsewhere.

### 7.4 The V5 Model Registry Pattern Will Propagate
ZeroClaw's V5 model registry (decoupling connections from models, enabling multi-agent on same endpoint) directly addresses a **pain point expressed in OpenClaw** (multi-agent configurations, live model switching). This architectural pattern—where provider credentials are bound separately from model selection—is likely to be adopted by Hermes Agent and QwenPaw as their multi-model use cases mature.

### 7.5 Security Hardening Is Accelerating Across the Board
Today's PR queues show **universal investment** in credential redaction (ZeroClaw), tools.deny enforcement (OpenClaw), PIN masking (ZeroClaw), and MCP error transparency (QwenPaw). This reflects a user base that has moved from experimentation to production deployment, where credential exposure in logs is a **regulatory and operational risk**.

### 7.6 Desktop UI Investment Signals Maturing User Base
Hermes Agent's desktop redesign and OpenClaw's ongoing sidebar/Gateway UI improvements indicate that **developer-facing UX** is a competitive differentiator. Users are no longer satisfied with terminal-only interfaces and expect consumer-grade desktop experiences. Projects without desktop clients (ZeroClaw's WebUI-only, QwenPaw's API-first) may need to invest in richer interfaces to capture broader adoption.

### 7.7 IPv6 Readiness Is Emerging
QwenPaw's PR #9224 (bracket IPv6 hosts) and PR #9223 (empty ID handling) address **network edge cases** that signal production deployments on IPv6 networks. This is a leading indicator of enterprise adoption where operators are deploying agents on modern network infrastructure.

---

*Cross-project analysis synthesized from GitHub activity data for 2026-12-12. Projects: OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>Let me analyze the GitHub data for Hermes Agent and create a structured project digest for 2026-12-12.

Key data points:
- 50 Issues updated in last 24h (33 open, 17 closed)
- 50 PRs updated in last 24h (37 open, 13 merged/closed)
- 1 new release: canary.20261212T065149Z-v1.0.2

Let me organize this into the requested sections:

1. **Today's Overview**: Assess overall activity, release, etc.

2. **Releases**: The canary release v1.0.2+canary.20261212T065149Z

3. **Project Progress**: Merged/closed PRs from the last 24h
- Looking at the PRs with status [CLOSED]: #168672, #168670, #168663, #165879
- Let me check which are actually merged vs closed

4. **Community Hot Topics**: Most active issues with comments
- #125702: 14 comments - Plugin discovery issue
- #163051: 13 comments - Desktop redesign tracker
- #49422: 13 comments - Feature request for keyboard shortcuts
- #150690: 12 comments - Gateway Group Chat regression
- #122813: 10 comments - gateway_state.json persistence
- #78007: 9 comments - A2A long tasks timeout

5. **Bugs & Stability**: Bugs ranked by severity (P1, P2, P3)
- Many P2 bugs related to desktop redesign, gateway, plugins
- iOS landscape rotation issue (#168671)
- Various regressions from desktop redesign

6. **Feature Requests & Roadmap Signals**:
- #49422: Keyboard shortcut customization (13 👍)
- #168662: Hide/minimize wait status


- #168674: Show GPUs separately

7. **User Feedback Summary**: Real pain points from issues

8. **Backlog Watch**: Long-unanswered important issues
- Some issues dating back to 2026-06-20 (#49422)
- Issues from 2026-09-13 (#110339)

Now let me format this into a proper digest.
</think>


# Hermes Agent Project Digest — December 12, 2026

## 1. Today's Overview

Hermes Agent maintained high activity on December 12, 2026, with 50 issues and 50 PRs updated in the last 24 hours. The project shipped **canary release v1.0.2+canary.20261212T065149Z**, accompanied by ongoing refinement of the recently merged desktop redesign (#152168). The community submitted multiple regression reports tied to the redesign, while several P2 bugs across gateway, plugins, and compression subsystems were disclosed. Four PRs reached closed/merged state, including a terminal watch-pattern fix and documentation updates, indicating continued progress on stabilization.

---

## 2. Releases

### ✅ canary.20261212T065149Z-v1.0.2
**Release Date:** December 12, 2026  
**Tag:** `canary.20261212T065149Z-v1.0.2`

This canary build advances the Hermes Desktop release train. No explicit changelog excerpt was provided in the release notes; users are advised to consult the [releases page](https://github.com/NousResearch/hermes-agent/releases) for detailed diffs.

**Downloads available for:**
- macOS Apple Silicon (M-series): DMG installer  
- Additional platform assets referenced at `https://hermes-assets.nousrese...` (URL truncated in source)

---

## 3. Project Progress

### Merged / Closed PRs (4 items)

| PR | Title | Area | Status |
|----|-------|------|--------|
| [#168672](https://github.com/NousResearch/hermes-agent/pull/168672) | gh pr checkout 168672 — Revert 2 revert 1 patch 1 | meta/e2e | Closed |
| [#168670](https://github.com/NousResearch/hermes-agent/pull/168670) | REFRESH "test(install-e2e): update tests start from v1.0.0 at the earliest" | CI/testing | Closed |
| [#168663](https://github.com/NousResearch/hermes-agent/pull/168663) | Update canary-e2e.yml | CI | Closed |
| [#165879](https://github.com/NousResearch/hermes-agent/pull/165879) | fix(terminal): watch patterns match a line that arrives in two reads | terminal | Closed (merged) |

**Key merged fix:** PR [#165879](https://github.com/NousResearch/hermes-agent/pull/165879) resolves a terminal notification bug where `terminal(background=true, notify=["SERVER READY"])` could miss phrases arriving split across two reads. The `_check_watch_patterns` scanner now handles multi-read spans correctly.

### Open PRs Advancing Today

| PR | Title | Priority | Area |
|----|-------|----------|------|
| [#168678](https://github.com/NousResearch/hermes-agent/pull/168678) | Add hermes-usage-dashboard to plugin catalog | — | plugins |
| [#168676](https://github.com/NousResearch/hermes-agent/pull/168676) | fix(plugin-catalog): bump web-search-plus to 6.0.0 | P3 | plugins |
| [#168675](https://github.com/NousResearch/hermes-agent/pull/168675) | perf(dashboard): share gateway state across channel cards per request | P2 | dashboard |
| [#168674](https://github.com/NousResearch/hermes-agent/pull/168674) | feat(desktop): show each GPU separately in the system-resources statusbar | P3 | desktop |
| [#168673](https://github.com/NousResearch/hermes-agent/pull/168673) | fix(desktop): Escape in a group room no longer stops the chat beside it | P2 | desktop |
| [#168669](https://github.com/NousResearch/hermes-agent/pull/168669) | fix(desktop): the agent's focus_pane opens Review for the chat that asked | P2 | desktop |
| [#168668](https://github.com/NousResearch/hermes-agent/pull/168668) | plugin-catalog: bump hermes-officecraft to 0.3.2 | P3 | plugins |
| [#168667](https://github.com/NousResearch/hermes-agent/pull/168667) | Slack: unmentioned thread replies silently dropped after hot reconcile | P2 | Slack/platform |
| [#168665](https://github.com/NousResearch/hermes-agent/pull/168665) | fix(desktop): drag agent card New chat (+) into a split pane | P2 | desktop |
| [#168655](https://github.com/NousResearch/hermes-agent/pull/168655) | feat(gateway): opt-in plain-HTTP RoomLink on a private LAN | P2 | gateway |
| [#168647](https://github.com/NousResearch/hermes-agent/pull/168647) | fix(agent): say what is unfinished instead of ending a turn on a promise | P2 | agent |
| [#168637](https://github.com/NousResearch/hermes-agent/pull/168637) | fix(desktop): open the Terminal pane from the chat bar's View menu on a phone | P2 | desktop |
| [#165635](https://github.com/NousResearch/hermes-agent/pull/165635) | fix(compression): keep skill file_path in pruned markers and quote steer messages | P2 | compression |
| [#152542](https://github.com/NousResearch/hermes-agent/pull/152542) | fix(nix): apply the patchelf fix only to patchelf 0.19 | P2 | install/nix |

---

## 4. Community Hot Topics

### Most Active Issues (by comment count)

1. **[#125702](https://github.com/NousResearch/hermes-agent/issues/125702)** — Plugin discovery: `.muse-plugin` not skipped  
   *14 comments | P2 | comp/cli, plugins*  
   The `superpowers` plugin logs "unsupported Agent Plugins schema" warnings because `.muse-plugin` directories are not being excluded from plugin discovery. Reporter notes an incomplete prior fix for #101962.

2. **[#163051](https://github.com/NousResearch/hermes-agent/issues/163051)** — Tracker: Desktop redesign bugs, UX problems, regressions  
   *13 comments | P2 | comp/desktop*  
   Master tracking issue for all regressions since the redesigned interface became default on 2026-12-02 (commit `b62d59b`). Currently enumerates multiple presentation losses including lost running-session indicators, missing sidebar levels, and hidden context-usage readouts.

3. **[#49422](https://github.com/NousResearch/hermes-agent/issues/49422)** — [Feature] Keyboard shortcut customization (Enter/send vs. newline)  
   *13 comments | P2 | desktop*  
   High community demand (8 👍) for customizable send/newline behavior, citing WeChat, QQ, and Feishu as precedents. Users report accidental message sends due to Enter being the default send key.

4. **[#150690](https://github.com/NousResearch/hermes-agent/issues/150690)** — Regression: gateway Group Chat disappears from sidebar  
   *12 comments | P2 | comp/gateway, desktop*  
   Regression since v0.22.6 where a Group Chat vanishes from the sidebar in all profiles except the creator's profile view.

5. **[#122813](https://github.com/NousResearch/hermes-agent/issues/122813)** — gateway_state.json active_agents not persisted on cron/API-server runs  
   *10 comments | P2 | comp/gateway, cron*  
   The `active_agents` count is only persisted at gateway start and inbound-turn boundaries, causing cron jobs to read 0 active agents and lose mid-job counts.

### Underlying Community Needs

- **Desktop UX parity:** Users expect the redesigned interface to match or exceed the classic shell's functionality. Multiple regression reports (#163051, #167403, #168396) indicate that the redesign introduced UI gaps.
- **Cross-platform reliability:** Platform adapter issues (Telegram, Slack) are surfacing around hot reconcile scenarios, indicating that dynamic platform reconfiguration needs hardening.
- **Configurability:** Feature requests like keyboard shortcut customization (#49422) and wait-status visibility (#168662) signal demand for more user control over UI behavior.

---

## 5. Bugs & Stability

### High-Priority (P1/P2) Bugs Reported Today

| Issue | Title | Severity | Area | Fix PR? |
|-------|-------|----------|------|---------|
| [#168671](https://github.com/NousResearch/hermes-agent/issues/168671) | [Mobile iOS beta] Landscape rotation causes screen shrink, keyboard overlap, app freeze | P2 | mobile/iOS | — |
| [#168661](https://github.com/NousResearch/hermes-agent/issues/168661) | Desktop chat pane: messages render reverse-chronological after context compression | P2 | desktop, compression | — |
| [#168600](https://github.com/NousResearch/hermes-agent/issues/168600) | Desktop re-attach evicts cached agent without consulting edge gate — compaction never runs | P2 | desktop, compression | — |
| [#168667](https://github.com/NousResearch/hermes-agent/issues/168667) | Slack: unmentioned thread replies silently dropped after hot reconcile | P2 | Slack | [#168667](https://github.com/NousResearch/hermes-agent/pull/168667) |
| [#168533](https://github.com/NousResearch/hermes-agent/issues/168533) | Plugin-loaded platform reconcile retires live adapter before building replacement | P2 | gateway, Telegram | — |
| [#168403](https://github.com/NousResearch/hermes-agent/issues/168403) | Telegram adapter stuck in polling after teardown timeout; profile marked token_in_use_elsewhere | P2 | gateway, Telegram | — |
| [#168523](https://github.com/NousResearch/hermes-agent/issues/168523) | Compression silently skipped when SessionDB lacks cooldown raw-row reader | P2 | agent, compression | — |
| [#168367](https://github.com/NousResearch/hermes-agent/issues/168367) | Background subagent returning NO_REPLY stored as normal summary, wakes parent turn | P2 | agent | — |
| [#166471](https://github.com/NousResearch/hermes-agent/issues/166471) | Cron job records "Last run ok" and suppresses alerts when tool fails + model replies [SILENT] | P2 | cron | — |

### Notable Desktop Redesign Regressions

| Issue | Title | Comments |
|-------|-------|----------|
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) | Desktop redesign tracker — bugs, UX problems, regressions | 13 |
| [#167403](https://github.com/NousResearch/hermes-agent/issues/167403) | New sidebar lost running-session indicator, adds second sidebar level, hides context-usage | 3 |
| [#168396](https://github.com/NousResearch/hermes-agent/issues/168396) | New Worktree / base-branch picker not discoverable in redesigned Windows UI | 1 |

### Resolved Today

| Issue | Title | Resolution |
|-------|-------|------------|
| [#158689](https://github.com/NousResearch/hermes-agent/issues/158689) | Desktop: 1–2s UI freeze when switching keep-alive sessions (INP ~1141ms) | Closed |
| [#166715](https://github.com/NousResearch/hermes-agent/issues/166715) | Desktop group-chat Stop exists but is icon-only | Closed (self-corrected) |
| [#168657](https://github.com/NousResearch/hermes-agent/issues/168657) | Kanban cards auto-moved to triage have no CLI exit | Closed |
| [#167048](https://github.com/NousResearch/hermes-agent/issues/167048) | Desktop Redesign — Skill toggles missing, "Show more" barely visible | Closed |

**Stability Assessment:** The desktop redesign continues to generate regression reports, with 9+ P2 bugs filed or updated today specifically mentioning the redesign. The team appears to be actively triaging via issue #163051. Platform adapter stability (Telegram, Slack) during hot reconcile scenarios is a secondary concern.

---

## 6. Feature Requests & Roadmap Signals

### High-Engagement Feature Requests

| Issue | Title | 👍 | Priority | Area |
|-------|-------|---|----------|------|
| [#49422](https://github.com/NousResearch/hermes-agent/issues/49422) | Configurable Enter/Ctrl+Enter send vs. newline | 8 | P2 | desktop, UX |
| [#168662](https://github.com/NousResearch/hermes-agent/issues/168662) | Setting to hide or minimise the 'Waiting for <model>' wait status | 0 | P3 | desktop |
| [#168674](https://github.com/NousResearch/hermes-agent/pull/168674) | Show each GPU separately in system-resources statusbar | 0 | P3 | desktop |

### Notable Feature-Adjacent PRs

- **[#168655](https://github.com/NousResearch/hermes-agent/pull/168655)** `feat(gateway): opt-in plain-HTTP RoomLink on a private LAN` (P2) — Would enable cross-gateway RoomLink without TLS on trusted LANs, addressing current `http://` restriction to loopback.
- **[#168552](https://github.com/NousResearch/hermes-agent/pull/168552)** `feat(voice): Grok Voice in CLI and Discord voice channels` (P3) — Salvage of #163685, bringing continuous conversation capability to terminal and Discord voice.

**Roadmap Signal:** The clustering of desktop UX improvements (split pane drag, phone-width Terminal access, GPU per-card display) suggests the team is investing in desktop polish. The keyboard shortcut customization request (#49422) has the highest reaction count among open feature requests, indicating strong user demand.

---

## 7. User Feedback Summary

### Pain Points

1. **Desktop Redesign Frustrations:** Multiple users report functional regressions — lost running-session indicators (#167403), undiscoverable menus (#168396), and inability to drag new chats into splits (#164317). The tracking issue #163051 is accumulating these reports systematically.

2. **Accidental Message Sends:** Issue #49422 highlights that Enter-to-send is "highly prone to accidental triggers." Users contrast Hermes unfavorably with consumer messaging apps (WeChat, QQ, Feishu) that allow customization.

3. **Platform Adapter Fragility:** Telegram and Slack adapters are experiencing issues during hot reconcile and teardown scenarios (#168533, #168403, #168667). One user experienced a 20-minute Telegram outage when a plugin import failure triggered adapter replacement.

4. **iOS Mobile Beta Quality:** Landscape rotation causes "screen shrink to half, keyboard overlap, and app freeze" (#168671), indicating the mobile app needs viewport/resize handling fixes before stable release.

### Positive Feedback Indicators

- Issue #166715 was self-closed after the reporter discovered the requested feature (room-level Stop) already existed, indicating the UI may be underselling available functionality rather than missing it.
- The terminal watch-pattern fix (#165879) addresses a subtle but real workflow blocker for background process monitoring.

---

## 8. Backlog Watch

### Long-Standing Issues Needing Maintainer Attention

| Issue | Title | Age | Comments | Status |
|-------|-------|-----|----------|--------|
| [#49422](https://github.com/NousResearch/hermes-agent/issues/49422) | Keyboard shortcut customization (Enter/Ctrl+Enter) | ~6 months (2026-06-20) | 13 | Open |
| [#110339](https://github.com/NousResearch/hermes-agent/issues/110339) | Kanban CLI: --triage cards have no supported exit path | ~3 months (2026-09-13) | 5 | Open |
| [#78007](https://github.com/NousResearch/hermes-agent/issues/78007) | A2A: long tasks (~2+ min) always fail due to client timeout vs. server reply window | ~4 months (2026-08-03) | 9 | Open |
| [#122813](https://github.com/NousResearch/hermes-agent/issues/122813) | gateway_state.json active_agents not persisted on cron runs | ~3 months (2026-09-25) | 10 | Open |
| [#125702](https://github.com/NousResearch/hermes-agent/issues/125702) | Plugin discovery: .muse-plugin not skipped | ~2.5 months (2026-09-27) | 14 | Open |

### Issues Without Active Fix PRs (P2+)

| Issue | Title | Area |
|-------|-------|------|
| [#150690](https://github.com/NousResearch/hermes-agent/issues/150690) | Group Chat disappears from sidebar except in creator's profile | gateway, desktop |
| [#150838](https://github.com/NousResearch/hermes-agent/issues/150838) | gateway.local_policy.v1 stores full profile config per session (state_meta bloat) | gateway, perf |
| [#140265](https://github.com/NousResearch/hermes-agent/issues/140265) | Repeat profile reconciliation removes cached lazy MCP tools but retains lazy markers | tools, MCP |
| [#168523](https://github.com/NousResearch/hermes-agent/issues/168523) | Compression silently skipped when SessionDB lacks cooldown raw-row reader | agent, compression |
| [#168367](https://github.com/NousResearch/hermes-agent/issues/168367) | Background subagent NO_REPLY stored as normal summary | agent |

**Backlog Assessment:** The A2A long-task timeout issue (#78007, 9 comments) and the Kanban triage exit-path issue (#110339) have been open for months with no apparent resolution path. The profile config bloat issue (#150838) represents a long-term data growth risk. Maintainer engagement on these items would reduce community frustration.

---

*Digest generated from Hermes Agent (NousResearch/hermes-agent) GitHub data for 2026-12-12.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to generate a structured project digest for QwenPaw (from agentscope-ai/QwenPaw GitHub repository) for the date 2026-12-12. Let me analyze the data provided and create a comprehensive digest following the sections requested.

Let me organize the information:

**Today's Overview:**
- 11 issues updated in last 24h (10 open/active, 1 closed)
- 10 PRs updated in last 24h (all open, 0 merged/closed)
- 0 new releases
- Very active day with many new bug reports and PRs

**Latest Releases:**
- None

**Latest Issues (11 total):**
1. #9134 [OPEN] - Feature request for Multiple Chat Agents (wheza99, 3 comments)
2. #9222 [OPEN] - Bug: CLI sends empty chat ID causing HTTP 422 (yaozy2020, 2 comments)
3. #9219 [OPEN] - Bug: WebSocket upgrade returns HTTP 500 (yaozy2020, 2 comments)
4. #8875 [CLOSED] - Bug: MCP streamable_http client masks errors (kuailiaojie, 2 comments)
5. #9215 [OPEN] - Workspace startup fails when transcript_catalog.db has orphan rows (hxx0611, 2 comments)
6. #9191 [OPEN] - Feature: UX optimization for MCP Tools & Permissions control (BorisPolonsky, 2 comments)
7. #6831 [OPEN] - Bug: Desktop local Whisper shows ffmpeg disabled on macOS (jackicy9736, 2 comments)
8. #9221 [OPEN] - Bug: Mocked Hub CLI leaves fake API endpoint (yaozy2020, 1 comment)
9. #9220 [OPEN] - Bug: app --port 0 leaves Relay target at port 0 (yaozy2020, 1 comment)


10. #9218 [OPEN] - Bug: Standalone Agent tools build invalid API URL with ::1 (yaozy2020, 1 comment)
11. #9216 [OPEN] - Bug: OUTBOUND_TARGET_UNKNOWN downgraded to INTERNAL_ERROR (hxx0611, 1 comment)

**Latest PRs (10 total):**
1. #9224 [OPEN] - fix(agents): bracket IPv6 hosts in agent API base URL (lorenzozanee, size/XS)
2. #9223 [OPEN] - fix(cli): don't send empty id from inline chats create (lumpen-mya, size/XS)
3. #8719 [OPEN] - feat(console): support runtime base-path deployment (yaozy2020, size/XXXL)
4. #9217 [OPEN] - fix(channels): preserve unknown outbound target errors (feiiiiii5, size/S)
5. #9210 [OPEN] - fix(providers): recognize STRATA prompt-only context overflow 400s (lorenzozanee, size/S)
6. #9214 [OPEN] - fix(providers): classify memory-guard rejection as transient (lorenzozanee, size/S)
7. #9154 [OPEN] - feat(chats): support pluggable session storage (niceIrene, size/XXL)
8. #9213 [OPEN] - docs(agents): guide parallel foreground delegation (blackirlsama, size/S)
9. #9212 [OPEN] - fix(audio): find Homebrew ffmpeg for local Whisper on macOS (jinglinpeng, size/S)
10. #9211 [OPEN] - test(app): make symlink-dependent app tests capability-aware (lorenzozanee, size/S)

The PR queue shows a mix of critical fixes across agents, CLI, providers, and audio subsystems, with several IPv6-related corrections and infrastructure improvements. Most items are tagged as size/S, indicating targeted changes, though #8719 stands out as a major feature addition. No merges occurred today, and there's an active pull request addressing IPv6 address handling.
</think>


# QwenPaw Project Digest — 2026-12-12

## 1. Today's Overview

QwenPaw maintains high activity with 11 issues and 10 pull requests updated in the last 24 hours, indicating intense development and community engagement. No new releases were published today. The project shows healthy PR velocity with multiple first-time contributors submitting fixes, though none have been merged yet—suggesting active review cycles. Notable attention is focused on stability issues, particularly around IPv6 handling, WebSocket upgrades, and CLI edge cases. The bug backlog is substantial with 10 open issues, while the PR queue contains both critical hotfixes and significant feature work.

## 2. Releases

**No new releases today.** The project remains at version 2.3.1b3 based on issue reports. Users on earlier versions should monitor the current PR queue for backport considerations.

## 3. Project Progress

### Pull Requests Submitted Today

| PR | Title | Author | Size | Status |
|----|-------|--------|------|--------|
| [#9224](https://github.com/agentscope-ai/QwenPaw/pull/9224) | fix(agents): bracket IPv6 hosts in the agent API base URL | lorenzozanee | XS | Open |
| [#9223](https://github.com/agentscope-ai/QwenPaw/pull/9223) | fix(cli): don't send an empty id from inline chats create | lumpen-mya | XS | Open |
| [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) | feat(console): support runtime base-path deployment | yaozy2020 | XXXL | Under Review |
| [#9217](https://github.com/agentscope-ai/QwenPaw/pull/9217) | fix(channels): preserve unknown outbound target errors | feiiiiii5 | S | Open |
| [#9210](https://github.com/agentscope-ai/QwenPaw/pull/9210) | fix(providers): recognize STRATA prompt-only context overflow 400s | lorenzozanee | S | Open |
| [#9214](https://github.com/agentscope-ai/QwenPaw/pull/9214) | fix(providers): classify memory-guard rejection as transient | lorenzozanee | S | Open |
| [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) | feat(chats): support pluggable session storage | niceIrene | XXL | Under Review |
| [#9213](https://github.com/agentscope-ai/QwenPaw/pull/9213) | docs(agents): guide parallel foreground delegation | blackirlsama | S | Open |
| [#9212](https://github.com/agentscope-ai/QwenPaw/pull/9212) | fix(audio): find Homebrew ffmpeg for local Whisper on macOS | jinglinpeng | S | Open |
| [#9211](https://github.com/agentscope-ai/QwenPaw/pull/9211) | test(app): make symlink-dependent app tests capability-aware | lorenzozanee | S | Open |

**Merged PRs today:** 0

### Features & Fixes Advancing

- **IPv6 Host Bracketing**: PR #9224 directly addresses issue #9218 by ensuring IPv6 addresses are RFC 3986 compliant
- **CLI Empty ID Fix**: PR #9223 resolves issue #9222, preventing HTTP 422 errors on `chats create`
- **Outbound Error Preservation**: PR #9217 fixes the bug reported in #9216 where `OUTBOUND_TARGET_UNKNOWN` was incorrectly downgraded
- **macOS ffmpeg Detection**: PR #9212 addresses the long-standing issue #6831 for Homebrew ffmpeg on Apple Silicon
- **Pluggable Session Storage**: Large feature PR #9154 introduces storage extension points
- **Runtime Base-Path Deployment**: Major console feature PR #8719 enables reverse proxy deployments

## 4. Community Hot Topics

### Most Active Discussions

| Topic | Type | Comments | Author | Key Insight |
|-------|------|----------|--------|-------------|
| [#9134 Multiple Chat Agents](https://github.com/agentscope-ai/QwenPaw/issues/9134) | Feature | 3 | wheza99 | Users want parallel agent execution in single requests |
| [#9222 CLI Empty ID Bug](https://github.com/agentscope-ai/QwenPaw/issues/9222) | Bug | 2 | yaozy2020 | CLI ergonomics regression in inline form |
| [#9219 WebSocket 500 Error](https://github.com/agentscope-ai/QwenPaw/issues/9219) | Bug | 2 | yaozy2020 | Date header conflict between worker and Uvicorn |
| [#8875 MCP Error Masking](https://github.com/agentscope-ai/QwenPaw/issues/8875) | Bug | 2 | kuailiaojie | **CLOSED** - MCP client masking 4xx errors |
| [#9215 Workspace Startup](https://github.com/agentscope-ai/QwenPaw/issues/9215) | Bug | 2 | hxx0611 | Orphan database rows cause complete startup failure |
| [#9191 MCP UX](https://github.com/agentscope-ai/QwenPaw/issues/9191) | Enhancement | 2 | BorisPolonsky | Tool permissions panel closes on every toggle |

### Underlying Needs Analysis

1. **Parallel Agent Execution (#9134)**: Strong interest in fire-and-forget agent delegation where multiple chat agents execute concurrently rather than sequentially. This reflects enterprise use cases requiring aggregated responses from specialized agents.

2. **Production Reliability**: Multiple issues (#9215, #9219, #9216) highlight gaps in error handling under edge conditions—orphaned data, header conflicts, and error type preservation. This suggests growing production deployment.

3. **Developer Experience (#9191)**: Users find the current MCP Tools & Permissions UI tedious for bulk operations, indicating need for better batch operations or persistent panel state.

## 5. Bugs & Stability

### Open Bugs Ranked by Potential Impact

| Priority | Issue | Title | Reporter | Fix PR? |
|----------|-------|-------|----------|---------|
| **High** | [#9216](https://github.com/agentscope-ai/QwenPaw/issues/9216) | OUTBOUND_TARGET_UNKNOWN downgraded, messages retried forever | hxx0611 | [#9217](https://github.com/agentscope-ai/QwenPaw/pull/9217) |
| **High** | [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) | Workspace fails to start with orphan DB row | hxx0611 | None |
| **High** | [#9219](https://github.com/agentscope-ai/QwenPaw/issues/9219) | WebSocket upgrade returns HTTP 500 | yaozy2020 | None |
| **Medium** | [#9220](https://github.com/agentscope-ai/QwenPaw/issues/9220) | `--port 0` leaves Relay target at port 0 | yaozy2020 | None |
| **Medium** | [#9218](https://github.com/agentscope-ai/QwenPaw/issues/9218) | Invalid API URL with IPv6 ::1 host | yaozy2020 | [#9224](https://github.com/agentscope-ai/QwenPaw/pull/9224) |
| **Medium** | [#9222](https://github.com/agentscope-ai/QwenPaw/issues/9222) | CLI sends empty chat ID causing HTTP 422 | yaozy2020 | [#9223](https://github.com/agentscope-ai/QwenPaw/pull/9223) |
| **Medium** | [#9221](https://github.com/agentscope-ai/QwenPaw/issues/9221) | Mocked Hub leaves fake API endpoint | yaozy2020 | None |
| **Low** | [#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831) | Desktop Whisper shows ffmpeg disabled on macOS | jackicy9736 | [#9212](https://github.com/agentscope-ai/QwenPaw/pull/9212) |

### Closed Bugs

- **[#8875] MCP streamable_http client masks server 4xx as "not connected"** — Resolved after community report exposed misleading error messages causing session teardowns.

### Severity Assessment

The most concerning pattern is **message delivery reliability** (#9216). Messages that can never be delivered being retried forever represents a potential resource exhaustion risk in production deployments. The workspace startup regression (#9215) also represents a critical data integrity concern where historical orphan records prevent all users from accessing the system.

## 6. Feature Requests & Roadmap Signals

### Active Feature Requests

| Request | ID | Author | Comments | Strategic Value |
|---------|-----|--------|----------|-----------------|
| Multiple Chat Agents | [#9134](https://github.com/agentscope-ai/QwenPaw/issues/9134) | wheza99 | 3 | High — enables complex orchestration |
| MCP Tools & Permissions UX | [#9191](https://github.com/agentscope-ai/QwenPaw/issues/9191) | BorisPolonsky | 2 | Medium — developer experience |

### Feature PRs Under Review

1. **Pluggable Session Storage (#9154)** — Major architectural addition allowing custom storage backends beyond SQLite. Positions project for enterprise deployments with existing data infrastructure.

2. **Runtime Base-Path Deployment (#8719)** — Enables container/orchestration-friendly deployments behind reverse proxies without rebuilding the Console. Critical for cloud-native adoption.

### Likely Near-Term Additions

Based on PR review status and issue engagement:
- IPv6 host bracket fixes will likely merge soon (straightforward XS fixes)
- macOS audio detection improvements for Apple Silicon
- Error classification refinements for provider integrations (STRATA, memory-guard)

## 7. User Feedback Summary

### Pain Points Reported

1. **macOS Desktop Usability**: Long-standing frustration with ffmpeg detection on Apple Silicon affecting voice features. Users have Homebrew installed but QwenPaw cannot find it.

2. **Production Edge Cases**: Reports highlight that real-world deployments encounter unexpected states (orphaned DB rows, IPv6 listeners, port assignment edge cases) that cause complete failures rather than graceful degradation.

3. **MCP Integration Rough Edges**: Tool permission workflow requires repeated UI interactions; error messages from MCP servers are being masked, causing confusion.

### Positive Signals

- Community is actively debugging and reporting precise issues with reproduction steps
- First-time contributors are successfully engaging (PRs #9223, #9213)
- MCP-related bug #8875 was closed, indicating responsiveness to community reports

### Dissatisfaction Themes

- **Error Recovery**: Users expect graceful degradation; orphan data causing complete startup failure is unexpected
- **Developer Onboarding**: CLI inline form regression suggests testing gaps in non-standard usage patterns

## 8. Backlog Watch

### Issues Requiring Maintainer Attention

| Age | Issue | Title | Status | Notes |
|-----|-------|-------|--------|-------|
| ~4 months | [#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831) | Desktop Whisper ffmpeg disabled on macOS | Open | Fix PR #9212 exists, needs merge |
| ~3 weeks | [#8875](https://github.com/agentscope-ai/QwenPaw/issues/8875) | MCP error masking | **Closed** | ✓ Resolved |
| ~2 days | [#9134](https://github.com/agentscope-ai/QwenPaw/issues/9134) | Multiple Chat Agents | Open | Needs architectural review |
| Today | [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) | Workspace startup failure | Open | Critical, no fix PR |
| Today | [#9216](https://github.com/agentscope-ai/QwenPaw/issues/9216) | Message delivery retry storm | Open | Fix PR #9217 exists |

### Stale Items

No issues appear to be unanswered for extended periods. The community is receiving responses within days.

### Recommended Priority Actions

1. **Review PR #9224 + #9223** — These XS hotfixes resolve active bugs and appear ready for merge
2. **Investigate #9215** — Critical workspace startup regression needs attention
3. **Advance #8719 or communicate timeline** — Large feature has been under review for ~1 month

---

*Digest generated from GitHub activity data for 2026-12-12. All links reference https://github.com/agentscope-ai/QwenPaw.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>Let me analyze this GitHub data for ZeroClaw and create a structured project digest for 2026-12-12.

Key data points:
- Issues updated in last 24h: 29 (24 open, 5 closed)
- PRs updated in last 24h: 50 (47 open, 3 merged/closed)
- New releases: 0

Let me organize the information:

**Today's Overview:**
- Very high activity with 29 issues and 50 PRs updated
- No new releases
- Multiple high-priority bugs being addressed
- Several large feature PRs in progress (V5 model registry, SimpleX channel, etc.)

**Releases:**
- None today

**Project Progress:**
Looking at merged/closed PRs - need to check which ones were actually merged vs just closed
- Issue #9779 [CLOSED] - SOPs dir bug fixed
- Issue #8794 [OPEN] - Web dashboard UI bug
- Issue #13267 [OPEN] - Memory injection bug
- Issue #13116 [CLOSED] - glob_search bug fixed
- Issue #13244 [CLOSED] - install.sh bug fixed
- Issue #11489 [CLOSED] - Config field labels feature
- Issue #11487 [CLOSED] - Confirm delete/reset feature

Looking at the PRs, I see many large ones from JordanTheJet addressing security issues:
- PR #13294 - fix for tools reading config.toml
- PR #13293 - fix for SOP step fields
- PR #13289 - fix for dropping secret URLs from channel errors
- PR #13288 - fix for Telegram bot token in errors
- PR #13292 - fix for config settings dropping
- PR #13290 - switch agent model between turns
- PR #13283 - migrate provider profiles to V5 model registry (HUGE)
- PR #13286 - bind device OIDC grants to provider incarnations


- PR #13285 - plugin polling improvements
- PR #13282 - docs for live agent model changes
- PR #13261 - docs for live model changes

The community is actively engaged with several RFCs and tracker items generating discussion. Roadmap to v1.0.0 has 8 comments, remote files tool RFC has 7 comments, and credential management feature has 7 comments. Memory system work is progressing with #8891 having 15 comments and #11119 with 4 comments tracking implementation of receiver discretionary session messaging.

Security and stability concerns are emerging as top priorities. A critical SOPs bug (#9779) silently prevented loading, a web dashboard UI issue (#8794) erases tool calls when stopping mid-work, memory injection returns consolidated or saved memories, and OpenAI device auth endpoint returns 404 errors. There's also a priority bug (#9661) affecting Gmail push notifications and a glob_search pattern bug that's been resolved. Several new features are queued including persistent memory rollout and the V1 roadmap.

Major initiatives are moving forward with V5 model registry migration as a multi-PR effort, live model switching capability for running agents, SimpleX messaging integration, and WebUI credential management. Personal identity number masking, channel plugin polling improvements, and the remote files tool with host integration are also in progress.
</think>


# ZeroClaw Project Digest — 2026-12-12

## 1. Today's Overview

ZeroClaw maintains **very high development velocity** with 29 issues and 50 PRs updated in the past 24 hours. No releases shipped today, but the team is deep in the execution phase of the V5 model registry migration—a cross-cutting architectural change touching providers, config, runtime, and the web UI. Security-focused bug fixes dominate the recent PR landscape, with JordanTheJet pushing patches to redact credentials from error messages and logs across Telegram, WeCom, DingTalk, and webhook channels. The community is actively engaging with RFCs and tracker epics, particularly around persistent memory and the v1.0.0 roadmap. The project appears healthy with no regressions reported today.

---

## 2. Releases

**No new releases today.** The last release activity predates this reporting window. The V5 model registry migration (PR #13283) is staged for integration but has not yet merged.

---

## 3. Project Progress

### Bug Fixes Merged/Closed Today

| # | Item | Status | Summary |
|---|------|--------|---------|
| #9779 | SOPs dir silent failure | ✅ CLOSED | Fixed `sops_dir` documented default not honoured by daemon; SOPs now load without explicit config |
| #13116 | glob_search pattern bug | ✅ CLOSED | Fixed absolute-pattern gate skipping `~/` and `C:\` paths |
| #13244 | install.sh dry-run bypass | ✅ CLOSED | Fixed `--preset full` and clone paths accepting unknown features |
| #11489 | Config field labels | ✅ CLOSED | Improved ZeroCode config field labels and access to full descriptions |
| #11487 | Confirm delete/reset | ✅ CLOSED | Added confirmation dialogs for consequential Config deletion and reset |

### Active High-Priority PRs Pushing Today

| # | Title | Risk | Size | Focus |
|---|-------|------|------|-------|
| [#13283](https://github.com/zeroclaw-labs/zeroclaw/pull/13283) | Migrate provider profiles to V5 model registry | High | XL | Decouples connections from models; enables dual-agent configs on same endpoint |
| [#13294](https://github.com/zeroclaw-labs/zeroclaw/pull/13294) | Read config.toml through the loader | High | XL | Tools re-read config through proper migration chain |
| [#13293](https://github.com/zeroclaw-labs/zeroclaw/pull/13293) | Write every SOP step field; refuse lossy saves | High | XL | `render_steps` now preserves all bullet keys |
| [#13292](https://github.com/zeroclaw-labs/zeroclaw/pull/13292) | Stop saves/pairing from dropping config settings | High | XL | Fixes schema migration of peer groups and allowlists |
| [#13290](https://github.com/zeroclaw-labs/zeroclaw/pull/13290) | Switch one agent's default model between turns | High | L | Enables live model handoff without daemon reload |
| [#13289](https://github.com/zeroclaw-labs/zeroclaw/pull/13289) | Drop secret URLs from WeCom/DingTalk/webhook errors | High | — | Redacts webhook tokens and access tokens from error output |
| [#13288](https://github.com/zeroclaw-labs/zeroclaw/pull/13288) | Keep Telegram bot token out of errors/logs | High | L | Redacts bot token from reqwest transport errors |
| [#13286](https://github.com/zeroclaw-labs/zeroclaw/pull/13286) | Bind device OIDC grants to provider incarnations | High | XL | Durable grant retirement on provider binding changes |

---

## 4. Community Hot Topics

### Most-Discussed Issues

| # | Title | Comments | Type | Signal |
|---|-------|----------|------|--------|
| [#8891](https://github.com/zeroclaw-labs/zeroclaw/issues/8891) | Persistent memory tracker: wire curation, relevance, operability planes | 15 | Tracker | **Memory system completeness** is a flagship initiative; community watches closely |
| [#9779](https://github.com/zeroclaw-labs/zeroclaw/issues/9779) | SOPs silently never load if `sops_dir` defaults used | 11 | Bug | Operators frustrated by silent failures; now closed |
| [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | Stopping agent mid-work erases tool calls and thinking | 9 | Bug | **Workflow-blocking** UX issue; actively needs triaging |
| [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) | Roadmap to v1.0.0 | 8 | Tracker | High community interest in release timeline and feature scope |
| [#12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690) | RFC: Remote Files tool with native host integration | 7 | RFC |Scoped credential grants for file ops are a **highly requested security feature** |
| [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) | Write-only WebUI credential management | 7 | Feature | Secrets UX and scoped references; prerequisite for #12690 |

### Active Feature PRs with Community Traction

| # | Title | Size | Status | Community Interest |
|---|-------|------|--------|-------------------|
| [#12316](https://github.com/zeroclaw-labs/zeroclaw/pull/12316) | Add SimpleX messaging, voice notes, encrypted calls | XL | Open | New channel parity; voice + encryption requested |
| [#12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) | Pass literal arguments to executables without shell | XL | Open | Security hardening for skill execution |
| [#12453](https://github.com/zeroclaw-labs/zeroclaw/pull/12453) | Edit canonical registry; select exact model references | XL | Open | V5 registry UI; model picker precision |
| [#12691](https://github.com/zeroclaw-labs/zeroclaw/pull/12691) | Show Codex subscription usage in web chat | XL | Open | Usage visibility for subscription management |

**Analysis:** The community is most engaged with (a) **memory system completeness**, (b) **security and credential scoping**, and (c) **V5 model registry**—reflecting operators who need multi-tenant, multi-model setups with strong isolation guarantees.

---

## 5. Bugs & Stability

### Open Bugs Ranked by Severity

| Severity | # | Title | Risk | Status |
|----------|---|-------|------|--------|
| **S1** | [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | Stopping agent mid-work erases tool calls and thinking from context | High | Open |
| **S2** | [#13267](https://github.com/zeroclaw-labs/zeroclaw/issues/13267) | Per-turn memory injection returns nothing without embedder | High | Open |
| **S2** | [#13116](https://github.com/zeroclaw-labs/zeroclaw/issues/13116) | `glob_search` skips absolute-pattern gate for `~/` and `C:\` | Medium | Closed ✅ |
| **S3** | [#10828](https://github.com/zeroclaw-labs/zeroclaw/issues/10828) | OpenAI device-code flow returns 404 | High | Open |
| **S3** | [#13246](https://github.com/zeroclaw-labs/zeroclaw/issues/13246) | Resetting session with pending title stores old topic | Low | Open |

### Stability Concerns

- **Memory consolidation fails silently** (#13267): With `embedding_provider = "none"`, consolidation stores `daily_*` and `core_*` rows but they are never injected into chat turns. This is a **degraded default-behavior bug** affecting all users who don't configure an embedder.
- **Web dashboard workflow erasure** (#8794): Stopping an agent mid-turn causes tool calls and reasoning to vanish from the next user message, making interrupted sessions difficult to resume. **No fix PR exists yet.**
- **Gmail push notification acking** (#9661): Dropped webhooks are still acknowledged, which can cause notification loss. Fix is in progress.
- **Dependency security advisories**: RUSTSEC-2026-0543 (chrono) and RUSTSEC-2026-0555 (chrono-tz) flagged as unmaintained; tracking in [#12505](https://github.com/zeroclaw-labs/zeroclaw/issues/12505).

---

## 6. Feature Requests & Roadmap Signals

### New Feature Requests Filed Today

| # | Title | Domain | Estimated Impact |
|---|-------|--------|-----------------|
| [#13287](https://github.com/zeroclaw-labs/zeroclaw/issues/13287) | Opt-in masking of personal identity numbers in provider requests | Privacy/Security | **High** — GDPR/regulatory compliance |
| [#13284](https://github.com/zeroclaw-labs/zeroclaw/issues/13284) | Poll channel plugin when HTTP request is answered | Performance | Medium — reduces message latency |
| [#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) | Change agent's model without reloading daemon | Usability | **High** — operators need live model switching |
| [#13269](https://github.com/zeroclaw-labs/zeroclaw/issues/13269) | Record which memory keys consolidation stored; add `turn_id` to done frame | Observability | Medium — debugging memory flows |
| [#13268](https://github.com/zeroclaw-labs/zeroclaw/issues/13268) | Opt-out of memory consolidation via `/ws/chat`; skip short messages | Performance | Medium — reduce unnecessary consolidation |

### Roadmap Signals

- **v1.0.0 roadmap** (#12712) is actively maintained with 8 comments; community is tracking release order and feature scope.
- **V5 model registry** is the dominant architectural theme. PRs #13283, #13290, #13261, #13282, #12453, #12452, and #12450 form a coordinated rollout.
- **ADR-017 implementation** (#12707): Daemon-held OIDC refresh grants for device sessions is tracked; slice 5 merged today as PR #13286.

**Prediction for next release:** The V5 model registry will likely land as a minor release (v0.11.x), with live model switching and security patches bundled. Persistent memory parity (#8891) and personal identity masking (#13287) may follow in v0.12.

---

## 7. User Feedback Summary

### Pain Points Surfaced

1. **Silent SOP failures** (#9779, now fixed): Users who relied on documented defaults had no indication that SOPs were not loading. This eroded trust in the configuration system.
2. **Interrupted session context loss** (#8794): Users who stop agents to correct direction lose all intermediate reasoning, forcing repetition.
3. **Config migration dropping settings** (#13292, in flight): Users on schema 1/2 who save config lose peer groups and allowlists, a data-loss risk during upgrade.
4. **Quickstart fails without `vi`** (#12890, now fixed): Fresh Linux installs without `vi` caused Quickstart to exit even when `nano` was available.

### Positive Signals

- **RFC process engagement**: Remote Files (#12690) and per-agent build runners (#12494) show operators contributing design proposals, indicating investment in the platform.
- **Multi-channel parity**: SimpleX integration (#12316) signals demand for protocol diversity beyond Slack/Discord/Matrix.
- **Security hardening appetite**: Personal identity masking (#13287) and literal argument passing (#12744) suggest a security-conscious operator base.

---

## 8. Backlog Watch

### Issues Needing Maintainer Attention

| # | Title | Age | Status | Why It Matters |
|---|-------|-----|--------|----------------|
| [#8891](https://github.com/zeroclaw-labs/zeroclaw/issues/8891) | Persistent memory tracker | 156 days | Open | Flagship epic; community waiting; 15 comments but no PR yet |
| [#11119](https://github.com/zeroclaw-labs/zeroclaw/issues/11119) | Implement receiver-discretionary session messaging | 78 days | Open | RFC #11027 implementation; ADR compliance |
| [#12505](https://github.com/zeroclaw-labs/zeroclaw/issues/12505) | Track chrono/chrono-tz RUSTSEC advisories | 25 days | Open | Dependency security; no safe upgrade path yet |
| [#12518](https://github.com/zeroclaw-labs/zeroclaw/issues/12518) | Track retirement of Python SSH task helper | 25 days | Blocked | Contributor blocked from updating assignees; needs maintainer action |
| [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) | Daemon-held OIDC refresh grants (ADR-017) | 17 days | Open | Security tracker; slice 5 merged but full rollout ongoing |

### PRs Awaiting Merge or Maintainer Review

| # | Title | Age | blockers |
|---|-------|-----|----------|
| [#12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) | Pass literal arguments to executables without shell | 16 days | needs-author-action |
| [#12450](https://github.com/zeroclaw-labs/zeroclaw/pull/12450) | Adopt canonical V5 registry and runtime model bindings | 27 days | stacked on #12457 |
| [#12316](https://github.com/zeroclaw-labs/zeroclaw/pull/12316) | Add SimpleX messaging, voice notes, encrypted calls | 33 days | no blockers listed |

**Priority attention recommended for:** #12744 (security improvement, author awaiting action), #12518 (contributor blocked from maintainer-only action), and the V5 stack (#12450 → #12452 → #12453 → #13283) to unblock the model registry rollout.

---

*Digest generated from ZeroClaw activity on 2026-12-12. Data sourced from GitHub API (zeroclaw-labs/zeroclaw).*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*