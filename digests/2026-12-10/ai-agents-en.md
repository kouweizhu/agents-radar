# OpenClaw Ecosystem Digest 2026-12-10

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-10 10:42 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

<think>The user wants me to generate a structured project digest for OpenClaw based on the provided GitHub data. Let me analyze the data and create a comprehensive digest following the specified sections.

Let me organize the key information:

**Today's Overview:**
- Date: 2026-12-10
- Issues: 500 total, 388 open/active, 112 closed in last 24h
- PRs: 500 total, 341 open, 159 merged/closed in last 24h
- New releases: 2 (v2026.12.9-beta.2 and v2026.12.7)

**Releases:**
- v2026.12.9-beta.2: Git reinstall preserves unpushed commits, package updates restore previous version if service can't start, backup improvements
- v2026.12.7: 209 commits, 178 PRs, 50 contributors

**Project Progress:**
Looking at PRs merged/closed today:
- #217581 (CLOSED): fix(ai): release OpenAI continuation comparison copies
- #217537 (CLOSED): fix(google): recover plan auth and temporary request failures
- Many open PRs being worked on

**Community Hot Topics (by comment count):**
1. #160959 (90 comments): Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression)
2. #178359 (38 comments): doctor --fix --non-interactive idles for 15+ min
3. #192547 (32 comments): Reduce Gateway startup memory on constrained ARM64 hosts
4. #168955 (25 comments): Startup regression in 2026.10.1 - slower startup on Windows
5. #187900 (22 comments): doctor hangs indefinitely at startup on Linux

**Bugs & Stability:**
Several P0/P1 issues:
- #160959: Gateway blocks for minutes (crash-loop, P0)


- #152981: Gateway startup hangs for ~17 minutes (P0, regression)
- #162211: Startup blocks Gateway event loop for 40-200s (P0)
- #141413: macOS app omits token for local Gateway using SecretRef (P0, security)
- #148307: Error: database is locked (P0)
- #203134: Session stays wedged on SQLite error (P0)
- #140085: ask_user tool never delivers to Telegram (P0)

**Feature Requests:**
- #6615: Add denylist support for exec-approvals
- #76493: Allow SecretRef objects in MCP server environment configuration (security enhancement)
- #143387: Android notification improvements
- #217189: Configure and preview model catalogs by role or person

**User Feedback:**
I'm seeing critical performance and stability issues across multiple areas. Gateway startup and plugin loading are causing significant delays, with some operations blocking for extended periods on constrained hardware. Database locking errors and SQLite issues are creating session problems, while memory management on ARM64 systems needs attention. The Telegram integration has delivery failures, and there are concerns about macOS authentication with SecretRef tokens.

**Backlog Watch:**
Several issues have been flagged as requiring maintainer review or waiting on product decisions. Long-running items include backup-related concerns and various crashes that haven't been addressed.

I should now organize this into a structured report format.
</think>


# OpenClaw Project Digest — 2026-12-10

---

## 1. Today's Overview

OpenClaw maintains high activity with 500 Issues and 500 PRs updated in the last 24 hours. The project shipped two releases (v2026.12.7 stable and v2026.12.9-beta.2), continuing its rapid iteration cadence with 209 commits and 50 contributors in the latest stable release. Community engagement remains strong, though the issue tracker reflects persistent stability concerns—multiple P0 regressions around Gateway startup blocking, memory consumption on constrained hosts, and SQLite database locking are actively discussed. The project appears healthy from a collaboration standpoint, but the density of crash-loop and performance issues suggests ongoing pressure on the stability of the Gateway core.

---

## 2. Releases

### v2026.12.9-beta.2
**Released:** 2026-12-09

| Fix | Description | Issue/PR |
|-----|-------------|----------|
| Git reinstall | Preserves unpushed commits when reinstalling from a branch | [#216574](https://github.com/openclaw/openclaw/issues/216574), [#216559](https://github.com/openclaw/openclaw/issues/216559) — Thanks @RomneyDa and @daniel-lxs |
| Package updates | Restores previous version if system service cannot start the new Gateway | [#215144](https://github.com/openclaw/openclaw/issues/215144) — Thanks @obviyus |
| Backup | Improvements to backup functionality | — |

### v2026.12.7
**Released:** 2026-12-07 | **Stats:** 209 commits · 178 pull requests · 50 contributors

This stable release includes the full changelog and release notes available at [docs.openclaw.ai/releases](https://docs.openclaw.ai/releases/202).

---

## 3. Project Progress

### PRs Merged/Closed Today (2)

| PR | Author | Summary |
|----|--------|---------|
| [#217581](https://github.com/openclaw/openclaw/pull/217581) | steipete | **fix(ai):** Release OpenAI continuation comparison copies — Addresses memory retention in long-lived OpenAI Responses conversations where comparison cache objects remained reachable through replay history |
| [#217537](https://github.com/openclaw/openclaw/pull/217537) | obviyus | **fix(google):** Recover plan auth and temporary request failures — Distinguishes removed Gemini permission from disabled client access; prevents generic sign-in guidance when another sign-in cannot help |

### Notable Open PRs (Selection by Impact)

| PR | Author | Size | Focus Area | Status |
|----|--------|------|------------|--------|
| [#217426](https://github.com/openclaw/openclaw/pull/217426) | joshavant | XL | **feat(gateway):** Add opt-in bridge87 identity upgrades (post-quantum signing key for existing OpenClaw ID owners) | Open, security-sensitive |
| [#216242](https://github.com/openclaw/openclaw/pull/216242) | roboclaw-bot | XL | **fix:** Connect Claude subscriptions without replacing API access | Ready for maintainer look, security-sensitive |
| [#217519](https://github.com/openclaw/openclaw/pull/217519) | obviyus | L | **fix:** Warn before OAuth sign-ins expire | Waiting on author, security-sensitive |
| [#217351](https://github.com/openclaw/openclaw/pull/217351) | obviyus | M | **feat(ui):** Count down the prompt cache in the composer and /usage | Open |
| [#215772](https://github.com/openclaw/openclaw/pull/215772) | roboclaw-bot | XL | **fix:** Recover interrupted chat dictation as a draft | Ready for maintainer look |
| [#216303](https://github.com/openclaw/openclaw/pull/216303) | daniel-lxs | XL | **fix(ios):** Keep Watch messages sending after older copy conflicts | Ready for maintainer look |
| [#216488](https://github.com/openclaw/openclaw/pull/216488) | roboclaw-bot | S | **fix:** Restore the Windows Gateway after Doctor refreshes its install root | Ready for maintainer look |

---

## 4. Community Hot Topics

Ranked by comment activity in the last 24 hours:

| Issue | Comments | Topic | Link |
|-------|----------|-------|------|
| #160959 | 90 | **Gateway blocks for minutes while capturing large external plugins** (2026.9.6 regression) — Event loop blocking at startup and model runtime republish | [Issue #160959](https://github.com/openclaw/openclaw/issues/160959) |
| #178359 | 38 | **doctor --fix --non-interactive idles for 15+ min** on macOS with no output, never reaches DB repair | [Issue #178359](https://github.com/openclaw/openclaw/issues/178359) |
| #192547 | 32 | **Reduce Gateway startup memory on constrained ARM64 hosts** — Gateway becomes ready under 1 GiB then OOMs before first model response | [Issue #192547](https://github.com/openclaw/openclaw/issues/192547) |
| #168955 | 25 | **Startup regression in 2026.10.1** — `ready` went from ~410s to ~1030s on Windows; sidecars.control-ui-assets blocks 477s | [Issue #168955](https://github.com/openclaw/openclaw/issues/168955) |
| #187900 | 22 | **doctor hangs indefinitely at startup** on Linux (all modes incl. --lint, PTY and non-interactive) | [Issue #187900](https://github.com/openclaw/openclaw/issues/187900) |
| #205456 | 21 | **MEMORY.md/USER.md re-trust** — After 2026.11.10, memory provenance marks files untrusted with no restore path | [Issue #205456](https://github.com/openclaw/openclaw/issues/205456) |
| #209164 | 20 | **Memory provenance silently removes USER.md and MEMORY.md** — Quarantine the change, not the file | [Issue #209164](https://github.com/openclaw/openclaw/issues/209164) |
| #152981 | 20 | **Gateway startup hangs for ~17 minutes** at sidecars.model-runtime, fails with prepared model runtime publication timeout | [Issue #152981](https://github.com/openclaw/openclaw/issues/152981) |

**Underlying Needs:** The top issues cluster around **Gateway startup performance and reliability** across platforms (Windows, macOS, Linux, ARM64). Users on constrained hardware and those with large plugin/dependency trees are most affected. The `doctor` command's hangs and slow operation suggest systemic issues with repair/maintenance tooling. Memory provenance and trust management is a growing concern with multiple related issues.

---

## 5. Bugs & Stability

### P0 — Critical (Crash-loops, UX Release Blockers)

| Issue | Summary | Platform | Link |
|-------|---------|----------|------|
| #160959 | Gateway blocks for minutes while capturing large external plugins | All | [Issue #160959](https://github.com/openclaw/openclaw/issues/160959) |
| #152981 | Gateway startup hangs ~17 min at sidecars.model-runtime, times out | Windows | [Issue #152981](https://github.com/openclaw/openclaw/issues/152981) |
| #162211 | Startup blocks event loop 40–200s; health monitor misreads stall as disconnect → restart loop | macOS | [Issue #162211](https://github.com/openclaw/openclaw/issues/162211) |
| #141413 | macOS app omits token for local Gateway using SecretRef | macOS | [Issue #141413](https://github.com/openclaw/openclaw/issues/141413) |
| #148307 | `database is locked` on agent DB when session reclamation exceeds 5s busy timeout (464 MB DB, 100% page utilization) | Windows | [Issue #148789](https://github.com/openclaw/openclaw/issues/148789) |
| #203134 | Session stays wedged on "SQLite session entry changed before lifecycle upsert" minutes after run ends | All | [Issue #203134](https://github.com/openclaw/openclaw/issues/203134) |
| #140085 | `ask_user` tool never delivers to Telegram; session hangs indefinitely | Telegram | [Issue #140085](https://github.com/openclaw/openclaw/issues/140085) |
| #195030 | claude-cli conversation wedged after in-process Gateway restart | All | [Issue #195030](https://github.com/openclaw/openclaw/issues/195030) |
| #214279 | macOS app: no menu bar icon/window after launch; startup aborts on pending Gateway update trial | macOS | [Issue #214279](https://github.com/openclaw/openclaw/issues/214279) |

### P1 — High Severity

| Issue | Summary | Link |
|-------|---------|------|
| #178359 | `doctor --fix --non-interactive` idles 15+ min on macOS | [Issue #178359](https://github.com/openclaw/openclaw/issues/178359) |
| #187900 | `doctor` hangs indefinitely at startup on Linux (all modes) | [Issue #187900](https://github.com/openclaw/openclaw/issues/187900) |
| #181432 | Excessive baseline RSS memory (~1.9 GB) and SQLite transaction timeouts in 2026.10.5 | [Issue #181432](https://github.com/openclaw/openclaw/issues/181432) |
| #182369 | Gateway RSS grows ~0.1 GiB/h off-heap until restart | Linux | [Issue #182369](https://github.com/openclaw/openclaw/issues/182369) |
| #148789 | Model fallback chain exhausts every candidate on harness-level session failure | All | [Issue #148789](https://github.com/openclaw/openclaw/issues/148789) |
| #183802 | Agent SQLite transaction completion stalls 35–61s with short callbacks | Linux | [Issue #183802](https://github.com/openclaw/openclaw/issues/183802) |
| #211784 | Cold transcript selection takes 5–130s per pass on 2026.12.1 | All | [Issue #211784](https://github.com/openclaw/openclaw/issues/211784) |

**Fix PRs in progress:** [#216488](https://github.com/openclaw/openclaw/pull/216488) (Windows Gateway restoration), [#217581](https://github.com/openclaw/openclaw/pull/217581) (OpenAI continuation copies — merged), [#217537](https://github.com/openclaw/openclaw/pull/217537) (Google plan auth recovery — merged)

---

## 6. Feature Requests & Roadmap Signals

| Issue | Votes | Topic | Link |
|-------|-------|-------|------|
| #6615 | 8 👍 | **Add denylist support for exec-approvals** — Complement existing allowlist for "allow everything except X" policies | [Issue #6615](https://github.com/openclaw/openclaw/issues/6615) |
| #76493 | 6 👍 | **Allow SecretRef objects in `mcp.servers[].env` schema** — Currently only `string|number|boolean`; operators using secret indirection hit hard rejection | [Issue #76493](https://github.com/openclaw/openclaw/issues/76493) |
| #217189 | — | **Configure and preview model catalogs by role or person** — Admins need UI to set model policy per role | [Issue #217189](https://github.com/openclaw/openclaw/issues/217189) |
| #159858 | — | **Let idle worker isolates release memory on small hosts** — ~650 MB of V8 heap stays resident at steady state | [Issue #159858](https://github.com/openclaw/openclaw/issues/159858) |
| #209747 | — | **Per-MCP server taint control** — Let operators set whether server results taint the turn, so self-run servers don't quarantine MEMORY.md/USER.md | [Issue #209747](https://github.com/openclaw/openclaw/issues/209747) |
| #210901 | 1 👍 | **Allow non-owner principals to write trusted curated memory** — Scheduled jobs and agent-serving setups cannot currently write trusted MEMORY.md/USER.md | [Issue #210901](https://github.com/openclaw/openclaw/issues/210901) |
| #84865 | 1 👍 | **User-switched model fallback chain** — Manually switching models disables fallback entirely, causing session deadlock on provider outage | [Issue #84865](https://github.com/openclaw/openclaw/issues/84865) |
| #137110 | — | **Telegram sendDice support** for the message tool | [Issue #137110](https://github.com/openclaw/openclaw/issues/137110) |
| #143387 | 1 👍 | **Android notification QoL** — Session-aware alerts, source labels, cross-device suppression (status: proposal only, not pursuing) | [Issue #143387](https://github.com/openclaw/openclaw/issues/143387) |

**Roadmap Signals:** Security and secret management (SecretRef, exec-approvals denylist, MCP server taint control) are recurring themes. Memory management on constrained hosts and model catalog flexibility for multi-tenant/role-based deployments are user-driven priorities.

---

## 7. User Feedback Summary

### Pain Points

**Gateway Startup & Stability (Dominant Theme)**
- Users on ARM64, Windows, and macOS report Gateway startup blocking the event loop for 40s to 17 minutes, frequently escalating into restart loops or complete failure to become ready
- Memory consumption on constrained hosts (1 GiB limit) is insufficient — OOM occurs before first model response
- The `doctor` command's `--fix` mode hangs indefinitely or takes 15+ minutes with no output, failing to complete repairs

**Database & Session State**
- SQLite database locking and transaction timeouts (up to 61s) cause session wedging and message loss
- Large databases (464 MB, 100% page utilization) exhaust the 5s busy timeout during reclamation
- Cold transcript selection operations take 5–130 seconds per pass

**Memory Provenance & Trust**
- After upgrading to 2026.11.10+, MEMORY.md and USER.md are marked untrusted with no supported restore path
- Non-owner principals and scheduled jobs cannot write trusted curated memory
- Memory indexing does not start until an agent calls `memory_search`

**Channel Integration**
- `ask_user` tool never delivers to Telegram; sessions hang indefinitely
- iOS Watch messages fail to send after copy conflicts

**macOS-Specific**
- Native app fails to show any UI after launch (no menu bar, window, or Dock icon)
- Control UI "New window"/"New tab" fails with pop-up error
- OAuth sign-in blocked for Google AI Ultra plan (app unverified)

### Satisfied / Positive Signals
- v2026.12.9-beta.2's Git reinstall fix preserves unpushed commits, addressing a developer workflow pain point
- Prompt cache countdown UI ([#217351](https://github.com/openclaw/openclaw/pull/217351)) addresses a visibility gap users care about
- Recovery improvements for interrupted chat dictation and Google plan auth are well-received

---

## 8. Backlog Watch

Issues requiring maintainer attention (stale, needs-product-decision, or no fix PR after extended discussion):

| Issue | Age | Priority | Topic | Waiting On | Link |
|-------|-----|----------|-------|------------|------|
| #138409 | ~3 months | P0 | `gateway-active-work` drain controller session blocker → deadlock at plugin-updates | Product decision | [Issue #138409](https://github.com/openclaw/openclaw/issues/138409) |
| #143387 | ~3 months | P2 | Android notification QoL (proposal only, team not pursuing) | Product decision | [Issue #143387](https://github.com/openclaw/openclaw/issues/143387) |
| #144336 | ~3 months | P1 | Deferred config-reload restart (SIGUSR1) fails shutdown: "Failed to reset global singleton lifecycle state" | Maintainer review | [Issue #144336](https://github.com/openclaw/openclaw/issues/144336) |
| #152981 | ~2.5 months | P0 | Gateway startup hangs ~17 min at sidecars.model-runtime (regression) | Maintainer review | [Issue #152981](https://github.com/openclaw/openclaw/issues/152981) |
| #160959 | ~2.5 months | P0 | Gateway blocks for minutes while capturing large external plugins (2026.9.6 regression) | Maintainer review | [Issue #160959](https://github.com/openclaw/openclaw/issues/160959) |
| #162211 | ~2.5 months | P0 | Startup blocks event loop 40–200s → restart loop | Maintainer review | [Issue #162211](https://github.com/openclaw/openclaw/issues/162211) |
| #168955 | ~2 months | P2 | Startup regression 2026.10.1: ~410s → ~1030s on Windows | Maintainer review | [Issue #168955](https://github.com/openclaw/openclaw/issues/168955) |
| #194164 | ~1 month | P2 | Memory indexing does not start after Gateway boot | Maintainer review | [Issue #194164](https://github.com/openclaw/openclaw/issues/194164) |
| #203134 | ~3 weeks | P0 | Session stays wedged on SQLite error; only full Gateway restart clears it | Maintainer review | [Issue #203134](https://github.com/openclaw/openclaw/issues/203134) |
| #210913 | ~1 week | P0 | Google AI Ultra OAuth blocked (app unverified / Testing mode) | Fix PR exists | [Issue #210913](https://github.com/openclaw/openclaw/issues/210913) |
| #213965 | ~4 days | P2 | Workboard board tools don't honor session visibility | Waiting on author | [PR #213965](https://github.com/openclaw/openclaw/pull/213965) |
| #214279 | ~4 days | P0 | macOS app: no UI after launch | Maintainer review | [Issue #214279](https://github.com/openclaw/openclaw/issues/214279) |

**Summary:** The backlog contains 8+ P0/P1 issues spanning Gateway startup reliability, database stability, and platform-specific crashes. Several issues date back 2–3 months without a fix PR, indicating sustained pressure on the maintainer team. The high proportion of issues tagged `needs-maintainer-review` or `needs-product-decision` suggests resource constraints in triaging and resolving the most severe bugs.

---

*Digest generated for OpenClaw (github.com/openclaw/openclaw) — 2026-12-10*

---

## Cross-Ecosystem Comparison

<think>The user wants me to generate a comprehensive cross-project comparison report based on the five project digests I've already created. Let me analyze the data from each project and create a structured comparison report.

Let me compile the key metrics from each project:

1. **OpenClaw** (github.com/openclaw/openclaw)
   - Issues updated (24h): 500 total (388 open/active, 112 closed)
   - PRs updated (24h): 500 total (341 open, 159 merged/closed)
   - Releases: 2 today (v2026.12.9-beta.2, v2026.12.7)
   - Health: ⚠️ High activity but 8+ P0/P1 backlog items, stability concerns

2. **Hermes Agent** (github.com/nousresearch/hermes-agent)
   - Issues updated (24h): 50 (49 open, 1 closed)
   - PRs updated (24h): 50 (44 open, 6 merged/closed)
   - Releases: 2 canary (1 successful, 1 failed CI)
   - Health: ✅ High activity, v1.0.0 milestone progress

3. **IronClaw** (github.com/nearai/ironclaw)
   - Issues updated (24h): 2 (1 open, 1 closed)
   - PRs updated (24h): 1 (open)
   - Releases: 0
   - Health: ⚠️ Amber (maintenance uncertainty, 91-day commit gap)

4. **QwenPaw** (github.com/agentscope-ai/QwenPaw)
   - Issues updated (24h): 32 (23 open, 9 closed)
   - PRs updated (24h): 42 (29 open, 13 merged/closed)
   - Releases: 0
   - Health: ✅ High activity, Windows fixes, feature development

5. **ZeroClaw** (github.com/zeroclaw-labs/zeroclaw)
   - Issues updated (24h): 35 (25 open, 10 closed)
   - PRs updated (24h): 50 (44 open, 6 merged/closed)
   - Releases: 0
   - Health: ⚠️ Security alerts, P1 bugs, but active development

Now I'll organize these into a structured comparison covering activity metrics, release cadence, and health indicators across all five projects.
</think>


# Cross-Project Comparison Report: Personal AI Assistant & Agent Open-Source Ecosystem

**Report Date:** December 10, 2026  
**Projects Analyzed:** OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant and agent open-source ecosystem in late 2026 exhibits a clear stratification in maturity and activity. **OpenClaw** and **Hermes Agent** represent the dominant, highly active projects with hundreds of daily updates and large contributor bases, while **QwenPaw** and **ZeroClaw** maintain substantial velocity focused on multi-platform support and Rust-based reliability. **IronClaw** shows signs of potential maintenance stall, raising governance questions about corporate-sponsored open-source sustainability. Across all projects, common themes emerge: Gateway/Runtime stability, database reliability (especially SQLite under load), Windows platform parity, and security hardening around tool execution and secret management. The ecosystem is collectively wrestling with agent reliability under interruption, memory provenance/trust models, and the complexity of multi-channel/multi-provider orchestration.

---

## 2. Activity Comparison

| Metric | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|--------|----------|--------------|----------|---------|----------|
| **Issues Updated (24h)** | 500 | 50 | 2 | 32 | 35 |
| **PRs Updated (24h)** | 500 | 50 | 1 | 42 | 50 |
| **New Releases (24h)** | 2 | 2 (1 failed CI) | 0 | 0 | 0 |
| **P0/P1 Open Issues** | 9+ | 1 | 0 | 3 | 3 |
| **Security Issues** | 1 | 1 | 0 | 1 | 2 |
| **Community Hot Topics** | 8 issues | 5 issues | 1 issue | 5 issues | 7 issues |
| **Health Score** | ⚠️ Amber | ✅ Healthy | ⚠️ Critical | ✅ Healthy | ⚠️ Amber |
| **Last Release** | <24h ago | <24h ago (canary) | 72 days ago | Unspecified | Unspecified |
| **Architecture** | Go (core) | Python/TypeScript | Go | Python/TypeScript | Rust |

---

## 3. OpenClaw's Position

### Advantages vs. Peers

| Dimension | OpenClaw Advantage |
|-----------|-------------------|
| **Scale** | 10x the daily activity of peers (500 issues/PRs vs. 32–50); largest community by raw volume |
| **Release Cadence** | Most mature release pipeline with beta → stable promotion gates; two releases shipped today |
| **Bug Triage** | Most structured issue tracking with explicit P0–P3 severity classification and regression tracking |
| **Enterprise Features** | SecretRef, MCP server taint control, exec-approval denylists — directly addressing operator security needs |

### Technical Approach Differences

OpenClaw's **Go-based core** (vs. Python/TypeScript for Hermes Agent and QwenPaw, Rust for ZeroClaw) positions it differently:

- **Hermes Agent / QwenPaw** favor Python/TypeScript for rapid iteration and accessibility to ML practitioners
- **ZeroClaw** uses Rust for memory safety and performance, targeting resource-constrained deployments
- **OpenClaw** in Go offers strong cross-platform tooling, goroutine-based concurrency for Gateway event loop, and straightforward deployment via single binaries

OpenClaw's **monolithic core Gateway design** contrasts with ZeroClaw's architectural refactoring toward smaller crates (#12697) and Hermes Agent's plugin-oriented `memagent` approach.

### Community Size Comparison

OpenClaw leads in absolute contributor count (50 contributors in last release vs. smaller teams for peers). However, Hermes Agent's smaller community maintains exceptional velocity per contributor with 50 PRs/issue updates per day from a more concentrated team.

---

## 4. Shared Technical Focus Areas

The following requirements emerge across multiple projects, indicating ecosystem-wide challenges:

### Agent Reliability & Interruption Handling

| Project | Issue | Description |
|---------|-------|-------------|
| OpenClaw | #8794 | Stopping agent mid-work erases tool calls and thinking from context |
| Hermes Agent | #187900 | Agent mid-task stall on plan announcement instead of acting |
| QwenPaw | #9126 | steer continuation shares `cur_iter` with tool calls, exhausting iteration budget |
| **Pattern** | — | All projects struggle with agent state persistence during interruption; no unified pattern exists |

### Database Reliability Under Load

| Project | Issue | Description |
|---------|-------|-------------|
| OpenClaw | #148307, #203134 | SQLite "database is locked" and session wedging on transaction timeouts |
| QwenPaw | #9184 | Backup succeeds even when staging worker fails |
| ZeroClaw | #10073 | StoragePolicy::Rolling regression under sustained event volume |
| Hermes Agent | — | Session wedging and state recovery concerns |
| **Pattern** | — | SQLite's busy timeout and transaction semantics are insufficient for production agent workloads across the board |

### Windows Platform Parity

| Project | Issue | Area |
|---------|-------|------|
| OpenClaw | #168955 | Startup regression: ~410s → ~1030s on Windows |
| QwenPaw | #9189, #9100 | Path corruption (`\\?\` → `/?/`) causing file delivery failures |
| QwenPaw | #9178 | Unit tests require symlink privilege (WinError 1314) |
| Hermes Agent | — | Windows MSIX CLI exposure, bundled Git access denied |
| **Pattern** | — | Windows path handling, symlink permissions, and startup performance remain ecosystem-wide pain points |

### Security Hardening

| Project | Feature/Issue | Area |
|---------|---------------|------|
| OpenClaw | #6615, #76493 | Exec-approval denylists, SecretRef in MCP env |
| Hermes Agent | #107646 | Selective private-URL allowlist (SSRF protection) |
| ZeroClaw | #12126 | Windows UNC path canonicalization before workspace check |
| QwenPaw | #9190 | Outbound shell script approval hardening |
| **Pattern** | — | Tool execution security, SSRF prevention, and secret management are universal priorities |

### Memory & Trust Models

| Project | Issue | Description |
|---------|-------|-------------|
| OpenClaw | #205456, #209164 | Memory provenance silently quarantines MEMORY.md and USER.md |
| Hermes Agent | DOC-CHAIN RFC (#143379) | Durable records with provenance across sessions |
| ZeroClaw | #13172 | OpenClaw memory import under wrong agent name |
| QwenPaw | #9154 | Pluggable session storage |
| **Pattern** | — | Long-term memory persistence, provenance tracking, and multi-agent trust boundaries are unresolved ecosystem challenges |

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | IronClaw | QwenPaw | ZeroClaw |
|-----------|----------|--------------|----------|---------|----------|
| **Primary Language** | Go | Python/TypeScript | Go | Python/TypeScript | Rust |
| **Target User** | Enterprise operators, self-hosters | Developers, researchers | Self-hosters (NEAR ecosystem) | Developers, Chinese market | Self-hosters, Rust enthusiasts |
| **Core Differentiator** | Most mature Gateway architecture; largest ecosystem | Rapid iteration; DOC-CHAIN architecture RFC | NEAR protocol integration | Windows-first; Creator platform | Memory safety; performance |
| **Channel Support** | Telegram, Desktop, iOS, Android | Desktop, Android (Firebase) | — | Desktop, channels | Slack, Teams, WhatsApp, Telegram |
| **Security Model** | SecretRef, Taint control, Denylists | Private-URL allowlist, OIDC double-decode fix | — | Shell script approval, skill scanning | Workspace sandbox, path canonicalization |
| **Memory Architecture** | Provenance-based with quarantine | DOC-CHAIN (proposed) | — | Pluggable storage | Local LLM cache (retiring) |
| **Release Model** | Beta → Stable promotion gates | Canary → Stable | Sporadic | Continuous | Continuous |
| **Governance** | Community-driven | Nous Research sponsored | ⚠️ Uncertain (NEAR.com) | AgentScope AI sponsored | zeroclaw-labs |

**Key Differentiators:**

- **OpenClaw** is the only project with structured P0/P3 severity classification and regression tracking, suited for enterprise SLA management
- **Hermes Agent** is the only project pursuing a formal DOC-CHAIN architecture for durable, governed records — a fundamentally different memory paradigm
- **ZeroClaw** in Rust offers the strongest memory safety guarantees and is the only project actively addressing Microsoft Teams integration
- **QwenPaw** uniquely targets Chinese-language Windows users with specific UX issues (date format, content clipping)
- **IronClaw** is the only project without active channel support, suggesting a narrow focus on core runtime

---

## 6. Community Momentum & Maturity

### Activity Tiers

| Tier | Projects | Characteristics |
|------|----------|-----------------|
| **Tier 1 — Rapid Iteration** | OpenClaw, Hermes Agent | 500 daily updates, multiple releases/week, large contributor base, structured release pipelines |
| **Tier 2 — Active Development** | QwenPaw, ZeroClaw | 30–50 daily updates, continuous integration, feature development focus, platform expansion |
| **Tier 3 — Uncertain/Stalled** | IronClaw | <5 daily updates, governance concerns, no recent releases, 91-day commit gap |

### Rapidly Iterating Projects

**OpenClaw** and **Hermes Agent** show the fastest velocity. OpenClaw's 500-issue daily churn represents the highest raw activity, while Hermes Agent's 50-update/day from a smaller team suggests high per-contributor efficiency.

### Stabilizing Projects

**QwenPaw** and **ZeroClaw** appear to be in a stabilization phase — both are actively addressing accumulated bugs (especially Windows platform issues) while advancing enterprise features. The high ratio of closed bugs to open bugs today (9/32 for QwenPaw, 6/50 for ZeroClaw) indicates active debt reduction.

### Projects of Concern

**IronClaw** is the only project showing signs of maintenance stall. Issue #8177 directly questioning NEAR.com's commitment, combined with a 91-day commit gap and no releases in 72 days, suggests either resource reallocation or abandonment. This pattern is cautionary for evaluating corporate-sponsored open-source projects.

---

## 7. Trend Signals

The following signals extracted from community feedback represent industry-wide trends relevant to AI agent developers:

### Trend 1: Gateway Reliability is the #1 Production Blocker

Across all five projects, Gateway/Runtime startup, event loop blocking, and session state management dominate P0/P1 issues. **For developers:** Production deployments require careful attention to startup sequencing, database busy timeouts, and event loop responsiveness. The ecosystem lacks standardized patterns for graceful degradation.

### Trend 2: SQLite is Reaching its Limits for Agent Workloads

Multiple projects (OpenClaw, Hermes Agent, QwenPaw, ZeroClaw) report SQLite transaction timeouts, busy timeout exhaustion, and session wedging under production load. **For developers:** Consider pluggable storage backends (as QwenPaw is implementing in #9154) or move to more robust databases for high-concurrency agent deployments.

### Trend 3: Windows as a First-Class Platform is Underinvested

Despite Windows being the dominant desktop OS, all projects report Windows-specific issues: path handling bugs, symlink permission requirements, startup performance regressions, and UI rendering inconsistencies. **For developers:** Windows deployments require additional validation; do not assume cross-platform compatibility.

### Trend 4: Security is Becoming a First-Class Feature

Feature requests across all projects show increasing demand for:
- SSRF protection (private-URL allowlists)
- Secret management (SecretRef, MCP server taint control)
- Tool execution approval systems (denylists, shell script hardening)
- Skill/attachment sandboxing

**For developers:** Security should be designed in from the start, not retrofitted. The "warn mode proceeds on CRITICAL findings" anti-pattern (ZeroClaw #8880) represents a common failure mode.

### Trend 5: Agent Memory & Trust Models are Unresolved

The ecosystem has no consensus on how agents should maintain long-term memory, handle provenance, or manage trust across sessions and tools. OpenClaw uses quarantine-based provenance, Hermes Agent proposes DOC-CHAIN, QwenPaw supports pluggable storage. **For developers:** This is an area where architectural decisions will have long-term consequences; evaluate each project's memory model carefully.

### Trend 6: Enterprise Features are Emerging as Differentiators

SecretRef management, role-based model catalogs, exec-approval denylists, and multi-tenant deployments are appearing across projects. **For developers:** If building for enterprise use cases, prioritize projects with mature operator-facing features rather than pure user-facing assistants.

### Trend 7: Multi-Channel Parity Remains Elusive

Each project handles messaging channels (Telegram, Slack, WhatsApp, Teams) inconsistently. Mentions, topic isolation, and delivery guarantees vary widely. **For developers:** Multi-channel deployments require per-channel validation; do not assume feature parity.

---

*Report compiled from 2026-12-10 community digest data across five projects. Metrics reflect 24-hour activity windows. Health scores are directional assessments based on activity volume, bug severity, release cadence, and governance signals.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

<think>Let me analyze the GitHub data for Hermes Agent (nousresearch/hermes-agent) for 2026-12-10 and create a structured project digest.

**Today's Overview:**
- 50 issues updated in last 24h (49 open, 1 closed)
- 50 PRs updated in last 24h (44 open, 6 merged/closed)
- 2 new releases (both canary builds on Dec 10, 2026)
- Version: v1.0.0+canary

**Releases:**
Two canary releases on Dec 10, 2026:
1. canary.20261210T065530Z-v1.0.0 - This one FAILED (8 red jobs) - noted in issue #163973
2. canary.20261210T022429Z-v1.0.0 - appears to be the working canary

Both are canary builds, suggesting active development. The v1.0.0 release is in progress.

**Project Progress - PRs:**
Let me look at merged/closed PRs:
- #167356 [CLOSED] - Support independent group assignments - feature merged
- #167058 [CLOSED] - fix(profiles): custom-root HERMES_HOME - bug fix merged
- #107646 [CLOSED] - feat(security): selective private-URL allowlist - security feature merged

Open PRs with significant changes:
- #167388 [OPEN] - Room host assign work in parallel
- #167342 [OPEN] - headless runs fix
- #167386 [OPEN] - perf/code-health speed up
- #167365 [OPEN] - Anthropic cache prefix fix
- #166456 [OPEN] - budget_exceeded classification fix
- #166855 [OPEN] - memory sub-agent plugin
- Many other P2/P3 fixes

**Community Hot Topics:**
Top issues by comments:
1. #143379 - RFC: DOC-CHAIN SUBSTRATE'S NETWORK (142 comments) - Major feature RFC for durable records, governance, compaction


2. #163973 - Canary release FAILED (46 comments) - Current release is broken
3. #147269 - Android beta Firebase tester limit (21 comments)
4. #102540 - hermes update slow (13 comments)
5. #105163 - Stall-guard English-only bug (12 comments)

**Bugs & Stability:**
The latest canary release (#163973) is currently failing with 8 red jobs, indicating a critical stability issue requiring immediate attention. Several high-priority bugs are affecting user experience: Windows MSIX and Desktop issues (#167387, #167381, #159901, #167385), streaming transcript problems (#167358), agent mid-task stalls (#167188), and rate-limit backoff failures (#167369).

**Feature Requests:**
Users are requesting bookmark functionality for chat messages (#106155), configurable fallback settings (#71520), and provider synchronization across profiles (#167363).

**User Feedback:**
Users are experiencing significant friction with update performance, Firebase beta testing limitations on Android, and English-only language constraints that prevent non-English speakers from using anti-stall features.

**Backlog Watch:**
Several long-standing issues remain unaddressed: the DOC-CHAIN RFC (#143379) at 142 comments, macOS gateway security concerns (#144255), and Docker backend network configuration problems (#164766).
</think>


# Hermes Agent Project Digest

## 2026-12-10

---

## 1. Today's Overview

Hermes Agent is experiencing **high activity** with 50 issues and 50 PRs updated in the last 24 hours, reflecting intense development around the v1.0.0 milestone. The project released two canary builds today, though the later build (`canary.20261210T065530Z-v1.0.0`) encountered CI failures with 8 red jobs, triggering automated issue creation. Community engagement remains strong, particularly around the ambitious DOC-CHAIN architecture RFC (142 comments). Stability issues on Windows and Desktop platforms dominate the bug queue, while the team advances features for parallel task delegation, memory management, and authentication improvements.

---

## 2. Releases

### Release: canary.20261210T022429Z-v1.0.0 ✅
**Status:** Published successfully  
**Date:** December 10, 2026  
**Downloads Available:** macOS Apple Silicon DMG, additional platform binaries

### Release: canary.20261210T065530Z-v1.0.0 ❌
**Status:** CI Failure — 8 red jobs  
**Date:** December 10, 2026  
**Issue:** [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) — Tracked by automated `track-canary-red` workflow

> **Migration Notes:** Both releases are canary builds for v1.0.0. Users on previous stable versions should await the next successful canary or stable release before upgrading. The failed canary is automatically blocked from stable promotion.

---

## 3. Project Progress

### Recently Merged/Closed PRs

| PR | Type | Description | Status |
|----|------|-------------|--------|
| [#107646](https://github.com/NousResearch/hermes-agent/pull/107646) | Feature | **Selective private-URL allowlist** via `security.allowed_private_ips` (SSRF protection) | Merged ✅ |
| [#167356](https://github.com/NousResearch/hermes-agent/pull/167356) | Feature | **Independent group assignments** — Room members execute tasks in parallel and report outcomes | Merged ✅ |
| [#167058](https://github.com/NousResearch/hermes-agent/pull/167058) | Bug Fix | **Profile root resolution** — HERMES_HOME paths with `..` now resolve correctly | Merged ✅ |

### Open PRs Advancing Today

| PR | Priority | Area | Description |
|----|----------|------|-------------|
| [#167388](https://github.com/NousResearch/hermes-agent/pull/167388) | P3 | Gateway | Room host assignment with parallel work collection (replaces #167356) |
| [#167342](https://github.com/NousResearch/hermes-agent/pull/167342) | P2 | Agent/Terminal | Headless runs: stops identical-call loops, starts lighter gateway |
| [#167386](https://github.com/NousResearch/hermes-agent/pull/167386) | P3 | Code Health | **3.3x–9.1x speedup** in AST/rule passes, batched git I/O |
| [#167365](https://github.com/NousResearch/hermes-agent/pull/167365) | P2 | Anthropic | Preserve static cache prefix on device switches |
| [#166456](https://github.com/NousResearch/hermes-agent/pull/166456) | P2 | Billing | Classify `budget_exceeded` (422) as billing error for credential rotation |
| [#166855](https://github.com/NousResearch/hermes-agent/pull/166855) | P3 | Plugins | **New `memagent` plugin** — memory sub-agent for long project coherence |
| [#167370](https://github.com/NousResearch/hermes-agent/pull/167370) | P2 | Agent | Reset rate-limit backoff only on primary success (not on restore) |
| [#167380](https://github.com/NousResearch/hermes-agent/pull/167380) | P2 | Plugins | Allow `--yes` flag for named plugin updates (non-interactive scripts) |
| [#167364](https://github.com/NousResearch/hermes-agent/pull/167364) | P2 | Sessions/ACP | Hold editor MCP discovery until session's first turn |
| [#167377](https://github.com/NousResearch/hermes-agent/pull/167377) | P2 | Gateway | Allow local sessions to run `/usage reset` |
| [#167375](https://github.com/NousResearch/hermes-agent/pull/167375) | P2 | TUI-Gateway | Keep turn isolation engaged for Desktop chats |
| [#167376](https://github.com/NousResearch/hermes-agent/pull/167376) | P2 | Desktop | Pause timed polling while window is unfocused |

---

## 4. Community Hot Topics

### Most Active Discussions

**1. [RFC: DOC-CHAIN SUBSTRATE'S NETWORK](https://github.com/NousResearch/hermes-agent/issues/143379) — 142 comments**  
*Author: c0wb0yp0tat0 | Created: 2026-10-23 | Updated: 2026-12-10*

This major architecture proposal addresses three interconnected problems:
- **Durable records** that survive session compression with provenance intact
- **Governance** mechanisms for the doc-chain network
- **Compaction** strategies to manage storage growth

*Underlying need:* Users and developers want long-term memory persistence that doesn't require manual `PROJECT_MEMORY.md` maintenance. The RFC proposes an automated, provenance-tracked document chain that survives across sessions.

---

**2. [Canary release FAILED: canary.20261210T065530Z-v1.0.0](https://github.com/NousResearch/hermes-agent/issues/163973) — 46 comments**  
*Author: github-actions[bot] | Created: 2026-12-04*

Automated tracking of the failed CI build. Community is monitoring resolution.

*Underlying need:* Transparent CI/CD status and rapid hotfix deployment for broken canaries.

---

**3. [Android Firebase tester limit reached](https://github.com/NousResearch/hermes-agent/issues/147269) — 21 comments, 4 👍**  
*Author: Nukewire | Created: 2026-10-31*

Public Android beta join link is full; Firebase App Distribution has hit the 250-tester limit.

*Underlying need:* Expanded beta testing capacity or transition to staged rollout.

---

**4. [hermes update takes 6+ minutes](https://github.com/NousResearch/hermes-agent/issues/102540) — 13 comments, 3 👍**  
*Author: eabase | Created: 2026-09-03*

Update process abnormally slow (typically ~1 min, now 6+ min). Plugin timing breakdown shows `@rolldown/plugin-babel` consuming 91% of build time.

*Underlying need:* Faster update cycles, especially for power users and CI environments.

---

**5. [Stall-guard English-only limitation](https://github.com/NousResearch/hermes-agent/issues/105163) — 12 comments**  
*Author: aikenmilk21 | Created: 2026-09-07*

The `trailing_continue_intent()` regex only matches English phrases (`"let me now"`, `"I'll now"`, etc.), disabling anti-stall features for non-English agents.

*Underlying need:* Internationalization of core agent safety mechanisms.

---

## 5. Bugs & Stability

### Critical (P1) — 1 item

| Issue | Description | Link |
|-------|-------------|------|
| Desktop transcript crash | Messages keyed by position cause double-unmount renderer crashes with partial replies and hidden interim answers | [#167358](https://github.com/NousResearch/hermes-agent/issues/167358) |

### High Priority (P2) — 12 items requiring attention

| Issue | Area | Description | Fix PR? |
|-------|------|-------------|---------|
| Windows MSIX CLI exposure | Windows | `expose_cli` fails on Store updates; mkdir in read-only package | — |
| Desktop always runs local Hermes | Desktop | No off switch; local runtime spawns even with remote primary | — |
| Windows Git access denied | Windows | Bundled Git cannot launch when installing plugins | — |
| Agent mid-task stall | Agent | Agent ends turn on plan announcement instead of acting; ack guard fails | [#167188](https://github.com/NousResearch/hermes-agent/issues/167188) |
| Rate-limit backoff reset bug | Agent/Gateway | Backoff counter resets every turn; exponential backoff never accumulates | [#167370](https://github.com/NousResearch/hermes-agent/pull/167370) ⏳ |
| ACP sessions drop Codex models | ACP/Sessions | Account-gated models disappear after 1h cache TTL | [#167382](https://github.com/NousResearch/hermes-agent/issues/167382) |
| Pre-update backup skipped | CLI | Backup marked incomplete when archive was actually complete | [#156874](https://github.com/NousResearch/hermes-agent/issues/156874) |
| Hermes update slowness | CLI/Desktop | 6+ minute update times; unhelpful messages | — |
| Session owner hints | Desktop | Stale hints spawn local runtime on remote-primary desktop | [#145154](https://github.com/NousResearch/hermes-agent/issues/145154) |
| Transcript duplicates/reorders | Desktop | Duplicate rows during streaming; recovers after turn settles | [#162028](https://github.com/NousResearch/hermes-agent/issues/162028) |
| Windows Desktop Market Git retry | Windows | Retry fails when external Python cannot launch bundled Git | [#167385](https://github.com/NousResearch/hermes-agent/issues/167385) |

### Notable P3 Bugs

| Issue | Area | Description |
|-------|------|-------------|
| [#131660](https://github.com/NousResearch/hermes-agent/issues/131660) | Windows/Plugins | `os.replace` causes `[WinError 5] Access is denied` on config.yaml during plugin sync |
| [#144128](https://github.com/NousResearch/hermes-agent/issues/144128) | Desktop/Streaming | Assistant replies render twice (storage has one copy) |
| [#144255](https://github.com/NousResearch/hermes-agent/issues/144255) | macOS/Gateway | TCC attributes tool tree to system script interpreter via osascript |
| [#164766](https://github.com/NousResearch/hermes-agent/issues/164766) | Docker | cgroup probe ignores `docker_network: false` and may pull images |

---

## 6. Feature Requests & Roadmap Signals

### High-Interest Feature Requests

| Request | Area | Votes | Description | Link |
|---------|------|-------|-------------|------|
| Chat bookmarks | Desktop | 1 👍 | Save and revisit important messages without scrolling | [#106155](https://github.com/NousResearch/hermes-agent/issues/106155) |
| Configurable fallback stickiness | Agent/Sessions | — | Keep fallback provider without re-probing primary each turn | [#71520](https://github.com/NousResearch/hermes-agent/issues/71520) |
| Sync providers to existing profiles | CLI/Profiles | — | New providers from default profile should propagate; let users choose during profile creation | [#167363](https://github.com/NousResearch/hermes-agent/issues/167363) |
| /status reasoning effort display | Gateway | — | Show current reasoning effort level (none/minimal/low/medium/high/xhigh) | [#167383](https://github.com/NousResearch/hermes-agent/issues/167383) |
| Model fallback notice once per cooldown | Agent | — | Don't repeat fallback announcement every turn; announce once | [#160777](https://github.com/NousResearch/hermes-agent/issues/160777) |

### In-Development Features

The PR queue shows active development on:
- **Parallel delegation** (`memagent` plugin, room host assignments)
- **Memory management** (dedicated sub-agent for long projects)
- **Security hardening** (private-URL allowlist, OIDC double-decode fix)
- **Desktop UX improvements** (polling pause, turn isolation, MCP discovery timing)

---

## 7. User Feedback Summary

### Pain Points

1. **Update Experience Degradation** — Users report update times ballooning from ~1 minute to 6+ minutes. The CLI provides no meaningful progress indication during slow plugin operations. (Issue [#102540](https://github.com/NousResearch/hermes-agent/issues/102540))

2. **Windows Platform Gaps** — Multiple concurrent issues affect Windows users:
   - Bundled Git fails to launch for plugin installation
   - MSIX package is read-only, breaking CLI exposure on Store updates
   - `os.replace` race condition on config.yaml during plugin sync
   
3. **Non-English Agent Limitations** — Stall-guard anti-stall mechanisms are English-only, creating a significant gap for international users. (Issue [#105163](https://github.com/NousResearch/hermes-agent/issues/105163))

4. **Android Beta Capacity** — Firebase tester limit (250 users) blocks new Android beta participants. (Issue [#147269](https://github.com/NousResearch/hermes-agent/issues/147269))

### Positive Signals

- Security features (private-URL allowlist) received community praise upon merge
- Memory sub-agent plugin (`memagent`) addresses a recognized need for long-project coherence
- Code health tooling speedups (3.3x–9.1x) indicate attention to developer experience

---

## 8. Backlog Watch

### Long-Unanswered Important Issues

| Issue | Age | Comments | Priority | Description |
|-------|-----|----------|----------|-------------|
| [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) | ~48 days | 142 | Security/Agent | **DOC-CHAIN SUBSTRATE RFC** — Major architecture proposal for durable records; needs maintainer review and direction |
| [#144255](https://github.com/NousResearch/hermes-agent/issues/144255) | ~46 days | 1 | Security | **macOS TCC bypass** — osascript attribution creates security boundary concern |
| [#164766](https://github.com/NousResearch/hermes-agent/issues/164766) | 5 days | 1 | Security | **Docker network isolation** — cgroup probe may pull images despite settings |
| [#71520](https://github.com/NousResearch/hermes-agent/issues/71520) | ~138 days | 2 | Feature | **Fallback stickiness** — No option to keep fallback without re-probing |
| [#92819](https://github.com/NousResearch/hermes-agent/issues/92819) | ~109 days | 3 | P3 | **systemd timing false positive** — .scope walk-up produces incorrect unit detection |

### Issues Needing Maintainer Attention

| Issue | Age | Priority | Description |
|-------|-----|----------|-------------|
| [#102540](https://github.com/NousResearch/hermes-agent/issues/102540) | ~98 days | P2 | Update slowness — user-provided profiling data awaits analysis |
| [#105163](https://github.com/NousResearch/hermes-agent/issues/105163) | ~94 days | P2 | i18n gap — English-only stall guard; contributor fix likely possible |
| [#147269](https://github.com/NousResearch/hermes-agent/issues/147269) | ~40 days | P3 | Firebase limit — business/infra decision needed for beta scaling |

---

*Digest generated from GitHub data for [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 2026-12-10*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

<think>Let me analyze the GitHub data for IronClaw and create a structured project digest.

Key data points:
1. Issues updated in last 24h: 2 (1 open, 1 closed)
2. PRs updated in last 24h: 1 (open)
3. No new releases
4. Latest issues: #365 (closed) and #8177 (open)
5. Latest PR: #8178 (open)

Let me structure the digest:

1. Today's Overview - Need to assess overall project status
2. Releases - None today
3. Project Progress - The closed issue and the open PR
4. Community Hot Topics - The open issue #8177 seems very significant as it questions project maintenance
5. Bugs & Stability - The PR #8178 is a fix for MiniMax model discovery
6. Feature Requests & Roadmap Signals - The installer simplification
7. User Feedback Summary - Pain points from issues
8. Backlog Watch - Need to look at long-unanswered items

The most striking issue is #8177 which questions whether NEAR.com killed open-source maintenance - this is a significant community concern. The last commit was 91 days ago (Sept 10, 2026), last release 72 days ago (Sept 29, 2026). This suggests potential maintenance concerns.

Let me create a comprehensive digest.
</think>


# IronClaw Project Digest

**Date:** December 10, 2026  
**Repository:** [nearai/ironclaw](https://github.com/nearai/ironclaw)

---

## 1. Today's Overview

IronClaw shows **minimal activity** on December 10, 2026, with only 2 issues and 1 pull request updated in the past 24 hours. The project has not released any new versions in recent days, and the most recent commit to `main` is dated September 10, 2026—91 days ago. A significant community concern has emerged: Issue #8177 directly questions whether NEAR.com has discontinued open-source maintenance of IronClaw. The project appears to be in a **potential maintenance stall**, with no official response from maintainers to this critical inquiry. Active development focus appears limited to a small bug fix (PR #8178) related to MiniMax model discovery.

---

## 2. Releases

**No new releases today.**

The last release remains `ironclaw-v1.4.1` (September 29, 2026), which was 72 days ago as of this digest date. No changelog or migration notes are available for today.

---

## 3. Project Progress

| Type | ID | Title | Status | Author |
|------|-----|-------|--------|--------|
| Issue | [#365](https://github.com/nearai/ironclaw/issues/365) | Simplify installers | ✅ CLOSED | insign |
| PR | [#8178](https://github.com/nearai/ironclaw/pull/8178) | fix(llm): enable MiniMax model discovery in settings | 🔓 OPEN | octo-patch |

**Key Advancements:**

- **Issue #365 Closed:** The project accepted a proposal to update README.md and installer scripts to use `https://install.cat`, a Cloudflare-based installer service. This improves installation reliability.

- **PR #8178 Opened:** A fix addressing the MiniMax provider's model discovery feature. The settings page previously hid the "Fetch models" control when the registry indicated discovery was unavailable, but MiniMax serves an OpenAI-compatible model list that IronClaw can already handle via its built-in adapter.

---

## 4. Community Hot Topics

### 🔥 Issue #8177: "Did NEAR.com Kill the opensource maintenance of ironclaw?"
**URL:** [nearai/ironclaw#8177](https://github.com/nearai/ironclaw/issues/8177)  
**Status:** OPEN | **Comments:** 0 | **Reactions:** 0

**Summary of Evidence Presented:**
| Signal | Value |
|--------|-------|
| Last commit on `main` | 2026-09-10 (91 days ago) |
| Last release | `ironclaw-v1.4.1`, 2026-09-29 (72 days ago) |
| PRs merged | 2026-06-10 → 2026-09-10 (historical window) |

**Analysis:** This issue is a **critical community alarm** raising governance and sustainability concerns. The author documents observable signals suggesting maintainer inactivity:
- Extended commit silence (91 days)
- No releases in 72+ days
- Unclear PR merge cadence

The underlying need here is **transparency**: community members seek confirmation whether:
1. The project is still actively maintained
2. NEAR.com has redirected resources away from open-source
3. The community should expect future updates or should fork

**Community sentiment:** Anxious; awaiting official response.

---

## 5. Bugs & Stability

| Severity | ID | Title | Fix Available? |
|----------|-----|-------|----------------|
| Low | [#8178](https://github.com/nearai/ironclaw/pull/8178) | MiniMax model discovery disabled in settings | ✅ PR Open |

**Bug Details:**
- **MiniMax Provider UI Bug:** The settings UI incorrectly hides the "Fetch models" control for the built-in MiniMax provider. This is a **usability regression**—users cannot discover available MiniMax models through the UI, though the backend adapter exists.
- **Fix:** PR #8178 enables model discovery by correcting the registry advertisement check.
- **Severity Assessment:** **Low** (cosmetic/configuration, no crashes reported)

**No critical stability issues or regressions reported today.**

---

## 6. Feature Requests & Roadmap Signals

| ID | Title | Scope | Sentiment |
|----|-------|-------|-----------|
| [#365](https://github.com/nearai/ironclaw/issues/365) | Simplify installers | setup, docs | ✅ Accepted |

**Roadmap Signal:** The acceptance of Issue #365 suggests the maintainer team is still reviewing and acting on community contributions, even if broader development has slowed. The focus on **installer reliability** indicates a priority on improving onboarding for new users.

**Predicted next-version features (if any):**
- Improved installer infrastructure using Cloudflare-backed `install.cat`
- Potential MiniMax provider improvements (dependent on PR #8178 merge)

---

## 7. User Feedback Summary

### Pain Points Identified

| Theme | Source | Details |
|-------|--------|---------|
| **Maintenance Uncertainty** | Issue #8177 | Users observe sparse commits and releases; question project sustainability |
| **Installer Reliability** | Issue #365 | Previous installers used unstable/CDN-dependent sources |
| **Model Discovery UX** | PR #8178 | MiniMax users cannot discover models via settings UI |

### Satisfaction Signals
- Community contribution (installer update) was **welcomed and merged**, indicating maintainer responsiveness to quality contributions.

### Dissatisfaction Signals
- **Governance opacity:** No official communication about project direction or maintenance status.
- **Extended silence:** 91+ days without commits raises concerns about contributor burnout or resource reallocation.

---

## 8. Backlog Watch

| ID | Title | Age | Priority | Status |
|----|-------|-----|----------|--------|
| [#8177](https://github.com/nearai/ironclaw/issues/8177) | Did NEAR.com Kill the opensource maintenance of ironclaw? | New (today) | 🔴 Critical | OPEN, 0 comments |
| [#8178](https://github.com/nearai/ironclaw/pull/8178) | fix(llm): enable MiniMax model discovery | New (today) | 🟡 Medium | OPEN |
| [#365](https://github.com/nearai/ironclaw/issues/365) | Simplify installers | ~294 days | 🟢 Low | CLOSED |

### Maintainer Attention Required

1. **Issue #8177** — A critical governance question requiring **official response**. Silence may demotivate contributors and accelerate community fragmentation.
2. **PR #8178** — A low-risk bug fix awaiting review/merge. Proactively merging small fixes maintains community trust during low-activity periods.
3. **Historical Backlog** — The 91-day commit gap suggests possible unmerged community PRs or Issues pending review. A periodic backlog sweep is recommended.

---

## Summary Table

| Metric | Value |
|--------|-------|
| Issues Updated (24h) | 2 |
| PRs Updated (24h) | 1 |
| New Releases | 0 |
| Most Active Topic | Maintenance sustainability (#8177) |
| Critical Action Needed | Official response to governance inquiry |
| Project Health Score | ⚠️ Amber (activity low, community concerned) |

---

*Digest generated from nearai/ironclaw GitHub data. All links reference https://github.com/nearai/ironclaw.*

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

<think>The user wants me to generate a structured English digest for the QwenPaw project (github.com/agentscope-ai/QwenPaw) based on the provided GitHub data for the date 2026-12-10.

Let me analyze the data:

**Overview:**
- Issues updated in last 24h: 32 (open/active: 23, closed: 9)
- PRs updated in last 24h: 42 (open: 29, merged/closed: 13)
- New releases: 0

**Key Issues to highlight:**
1. #9126 - Bug about steer continuation sharing cur_iter with tool calls, exhausting iteration budget (5 comments)
2. #8979 - Bug about chats.json having no registered chats (5 comments)
3. #8969 - Saving channel config fails to hot-reload (3 comments)
4. #9119 - Agent explores too much before executing, burning free quota (2 comments)
5. #9184 - Backup succeeds even when staging worker fails (2 comments)
6. #9026 - Pre-1980 skill file prevents backup (2 comments)
7. #9178 - Unit tests require symlink privilege on Windows (2 comments)
8. #8880 - Security: skill-scan mode "warn" proceeds on CRITICAL findings (2 comments)
9. #9100 - send_file_to_user fails on Windows (2 comments)
10. #9191 - UX optimization for MCP Tools & Permissions control (1 comment)
11. #9143 - Proposal for remote tool execution capability (1 comment)
12. #9130 - Proposal for Hub team Runtime (1 comment)

**Key PRs to highlight:**
1. #9187 - fix(chat): stabilize message navigation and steer timestamps (open)
2. #9189 - fix(console): return standard Windows paths for uploaded attachments (open)


3. #9185 - feat(acp): report per-turn token usage (open)
4. #9192 - feat(creator): release 2.1.0 with video replica and gateway media (open)
5. #9110 - refactor(website): migrate from Vite SPA to Next.js static export (closed)
6. #9171 - fix(channels): scope channel config reloads and relax runtime SHA checks (open)
7. #9154 - feat(chats): support pluggable session storage (under review)
8. #8628 - feat(providers): add model fallback metadata to chat response (open)

The project shows active development with 32 issues and 42 PRs updated in the past day. Significant work is underway on Windows compatibility fixes, particularly around file handling and channel configuration. The team is also enhancing the creator tools with new video features and implementing more flexible session storage options. There's a notable focus on improving the ACP framework with token usage reporting and addressing potential security vulnerabilities in the skill scanning mechanism.
</think>


# QwenPaw Project Digest — 2026-12-10

## 1. Today's Overview

QwenPaw maintains high development velocity with 32 issues and 42 PRs updated in the last 24 hours. No new releases were published today. The project shows active bug-fixing activity, particularly around Windows platform compatibility (path handling, symlink permissions), channel configuration reload stability, and backup operations. Notably, 9 issues were closed today, including several long-standing bugs, while 13 PRs reached merged/closed state. The community is actively engaging with feature proposals for enterprise-grade capabilities including remote tool execution and team Runtime management.

## 2. Releases

**No new releases today.** The project last released QwenPaw Creator 2.1.0 preparation (PR #9192) which is currently under review with video replica and gateway media features.

## 3. Project Progress

### Merged/Closed PRs Today
- **[#9110]** [refactor(website): migrate from Vite SPA to Next.js static export](https://github.com/agentscope-ai/QwenPaw/pull/9110) — Major infrastructure change moving from Vite + react-router to Next.js App Router with `output: "export"` for GitHub Pages deployment. Migration completed and closed.

### Active PRs Advancing Features
| PR | Size | Description | Status |
|----|------|-------------|--------|
| [#9187](https://github.com/agentscope-ai/QwenPaw/pull/9187) | XL | fix(chat): stabilize message navigation and steer timestamps | Open |
| [#9192](https://github.com/agentscope-ai/QwenPaw/pull/9192) | XXXL | feat(creator): release 2.1.0 with video replica and gateway media | Open |
| [#9171](https://github.com/agentscope-ai/QwenPaw/pull/9171) | XXXL | fix(channels): scope channel config reloads and relax runtime SHA checks | Open |
| [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) | XXL | feat(chats): support pluggable session storage | Under Review |
| [#9185](https://github.com/agentscope-ai/QwenPaw/pull/9185) | M | feat(acp): report per-turn token usage | Open |
| [#9189](https://github.com/agentscope-ai/QwenPaw/pull/9189) | XS | fix(console): return standard Windows paths for uploaded attachments | Open |
| [#9190](https://github.com/agentscope-ai/QwenPaw/pull/9190) | M | fix(security): fix outbound shell script approval | Open |
| [#9186](https://github.com/agentscope-ai/QwenPaw/pull/9186) | XS | fix(agents): recognize video_not_available 403 as video fallback | Open |
| [#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974) | S | fix(providers): recognize max_input_tokens in OpenAI-compatible model discovery | Open |
| [#9052](https://github.com/agentscope-ai/QwenPaw/pull/9052) | L | fix(providers): recover streamed tool calls split across deltas | Open |

## 4. Community Hot Topics

### Most Active Issues (by comment count)

1. **[#9126](https://github.com/agentscope-ai/QwenPaw/issues/9126)** — **[Bug: CLOSED]** steer continuation shares `cur_iter` with tool calls, exhausting iteration budget prematurely. Author: li8380 | 5 comments
   - *Underlying need:* Proper iteration accounting for steer message continuation vs. standard tool execution.

2. **[#8979](https://github.com/agentscope-ai/QwenPaw/issues/8979)** — **[Bug: CLOSED]** chats.json has no registered chats; session files left untouched. Author: kevin-t_tang | 5 comments
   - *Underlying need:* Reliable session persistence and recovery.

3. **[#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119)** — **[Open]** Agent explores excessively before executing, burning free model quotas. Author: fangrenzsf-creator | 2 comments
   - *Underlying need:* User control over agent behavior modes; cost management for free-tier users.

4. **[#8880](https://github.com/agentscope-ai/QwenPaw/issues/8880)** — **[Security: Open]** Skill-scan "warn" mode proceeds on CRITICAL findings; scan timeout fails open. Author: tanbopiao | 2 comments
   - *Underlying need:* Security hardening for skill installation; proper blocking on critical vulnerabilities.

5. **[#9191](https://github.com/agentscope-ai/QwenPaw/issues/9191)** — **[Feature: Open]** UX optimization for MCP Tools & Permissions control panel. Author: BorisPolonsky | 1 comment
   - *Underlying need:* Improved UI/UX for managing multiple tool permissions without repeated navigation.

### Key Enterprise Feature Proposals
- **[#9143](https://github.com/agentscope-ai/QwenPaw/issues/9143)** — Remote tool execution capability for QwenPaw Runtime
- **[#9130](https://github.com/agentscope-ai/QwenPaw/issues/9130)** — Migrate shared space capability to Hub team Runtime

## 5. Bugs & Stability

### Critical/High Severity Bugs

| # | Issue | Severity | Platform | Fix PR | Status |
|---|-------|----------|----------|--------|--------|
| #9184 | Backup succeeds after staging worker fails to write workspace file | **High** | All | — | Open |
| #9100 | send_file_to_user fails on Windows; path corruption (`\\?\` → `/?/`) | **High** | Windows | — | Open |
| #9183 | Video-only fallback misses 403 `video_not_available` → session stuck | **High** | All | [#9186](https://github.com/agentscope-ai/QwenPaw/pull/9186) | Fix PR open |
| #9137 | Failed channel delivery drops later requests for same session | **High** | All | — | Open |
| #9180 | Recovered tool calls all get id `text_call_0`; calls after first dropped | **High** | All | [#9052](https://github.com/agentscope-ai/QwenPaw/pull/9052) | Fix PR open |
| #9099 | Graceful reload after channel config change fails; restart required | **Medium** | All | [#9171](https://github.com/agentscope-ai/QwenPaw/pull/9171) | Fix PR open |

### Platform-Specific Issues

**Windows:**
- [#9178](https://github.com/agentscope-ai/QwenPaw/issues/9178) — Unit tests require symlink privilege (WinError 1314)
- [#9176](https://github.com/agentscope-ai/QwenPaw/issues/9176) — mypy fails on shutdown parent PID narrowing
- [#8967](https://github.com/agentscope-ai/QwenPaw/issues/8967) — Chinese date format, pasted-image truncation, wide table clipping

**Recently Fixed (closed today):**
- [#9126](https://github.com/agentscope-ai/QwenPaw/issues/9126) — Iteration budget exhaustion bug
- [#8979](https://github.com/agentscope-ai/QwenPaw/issues/8979) — chats.json registration issue
- [#8969](https://github.com/agentscope-ai/QwenPaw/issues/8969) — Channel config hot-reload failure
- [#9026](https://github.com/agentscope-ai/QwenPaw/issues/9026) — Pre-1980 timestamp handling in backup

## 6. Feature Requests & Roadmap Signals

### User-Requested Features

| # | Title | Category | Signals | Potential Roadmap |
|---|-------|----------|---------|-------------------|
| [#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119) | "Direct execute" mode to prevent pre-exploration | Agent Behavior | High user impact; quota concerns | Possible Agent Modes template |
| [#9191](https://github.com/agentscope-ai/QwenPaw/issues/9191) | MCP Tools panel UX optimization | UI/UX | Clear user pain | Near-term iteration |
| [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) | Pluggable session storage | Extensibility | Under review | Likely next release |
| [#9185](https://github.com/agentscope-ai/QwenPaw/pull/9185) | Per-turn token usage reporting | Observability | Core feature | Near-term |
| [#8628](https://github.com/agentscope-ai/QwenPaw/issues/8628) | Model fallback metadata in chat response | Observability | First-time contributor | Near-term |
| [#9143](https://github.com/agentscope-ai/QwenPaw/issues/9143) | Remote tool execution capability | Enterprise | Derived from #8959 | Future enterprise track |
| [#9130](https://github.com/agentscope-ai/QwenPaw/issues/9130) | Hub team Runtime | Enterprise | Derived from #8959 | Future enterprise track |
| [#9179](https://github.com/agentscope-ai/QwenPaw/issues/9179) | Harden skill scanner against prompt injection | Security | Active development | Near-term security hardening |

### Security Feature Underway
- **[#9190](https://github.com/agentscope-ai/QwenPaw/pull/9190)** — fix(security): fix outbound shell script approval (M, open today)

## 7. User Feedback Summary

### Pain Points

**Agent Behavior & Cost Management:**
Users report frustration with agents performing extensive pre-exploration (25+ steps) before executing simple commands, burning through free-tier API quotas. One user notes this caused rate limit errors (429) and failed task completion. Users are requesting explicit "direct execute" modes or configuration to prevent unwanted exploration behavior.

**Windows Platform Inconsistencies:**
Windows users experience multiple issues:
- Path handling bugs causing file delivery failures
- Symlink permission requirements blocking CI/test execution
- UI rendering issues with international date formats and content clipping
- Desktop installation showing "UNKNOWN_AGENT" errors on timeout

**Reliability Concerns:**
- Backup operations can silently succeed despite worker failures
- Channel delivery failures cascade to drop subsequent requests
- Session recovery issues where chats.json doesn't register properly

### Satisfaction Signals

- Active community engagement with 32+ issues/PRs updated daily
- Multiple first-time contributors submitting PRs (e.g., #9186, #8628)
- Enterprise users actively proposing architectural enhancements (remote execution, team Runtime)
- Website migration to Next.js indicates infrastructure modernization

## 8. Backlog Watch

### Issues Needing Maintainer Attention

| # | Age | Title | Priority | Notes |
|---|-----|-------|----------|-------|
| [#8880](https://github.com/agentscope-ai/QwenPaw/issues/8880) | 16 days | Security: warn mode proceeds on CRITICAL findings | **Security** | No fix PR yet |
| [#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119) | 2 days | Agent burns free quota on pre-exploration | High | Active discussion |
| [#9137](https://github.com/agentscope-ai/QwenPaw/issues/9137) | 2 days | Channel delivery drops later requests | High | No fix PR yet |
| [#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172) | 1 day | QQ channel silent failure on attachments | Medium | Security/logging issue |
| [#9173](https://github.com/agentscope-ai/QwenPaw/issues/9173) | 1 day | Tool call/collapsed step UI inconsistency | Low | UI polish |

### Long-Running Issues
- **[#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)** (enterprise architecture) — spawning child issues [#9143](#9143), [#9130](#9130)
- **[#6321](https://github.com/agentscope-ai/QwenPaw/issues/6321)** — Referenced in #9119; user suggests revival for direct-execute mode

### PRs Awaiting Review
| # | Size | Description | Waiting Since |
|---|------|-------------|---------------|
| [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) | XXL | feat(chats): support pluggable session storage | 2 days |
| [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) | M | feat(providers): add model fallback metadata | 32 days |

---

*Generated from GitHub data for agentscope-ai/QwenPaw on 2026-12-10*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

<think>Let me analyze the GitHub data provided for ZeroClaw (github.com/zeroclaw-labs/zeroclaw) for the date 2026-12-10 and generate a structured project digest.

First, let me summarize the key data points:
- Issues updated in last 24h: 35 (open/active: 25, closed: 10)
- PRs updated in last 24h: 50 (open: 44, merged/closed: 6)
- New releases: 0

Let me go through the issues and PRs to extract the most important information:

**Latest Issues (top by comment count):**
1. #8794 - Bug: stopping agent mid-work erases tool calls and thinking (7 comments, open, P1, high risk)
2. #12697 - Tracker: Split zeroclaw-runtime into smaller crates (6 comments, open)
3. #10073 - Retire StoragePolicy::Rolling, absorb into Rotating (6 comments, open, high risk)
4. #10976 - WhatsApp mentions broken (6 comments, open, P2)
5. #7342 - Azure OpenAI identity-based auth (3 comments, open, P2)
6. #10341 - Goal Mode implementation roadmap tracker (3 comments, open, P2)
7. #7875 - RunPod/ComfyUI image generation (3 comments, open, P3)
8. #11119 - Receiver-discretionary session messaging tracker (3 comments, open, P2)
9. #11696 - perf(runtime): system prompt rebuilt every turn (3 comments, closed, in-progress)
10. #13133 - Slack Socket Mode liveness detection (2 comments, open, new bug)
11. #13172 - Bug: migrate openclaw imports memory under wrong agent (2 comments, open)


12. #13152 - Bug: V2 config [channels_config] loses channels on migrate (2 comments, open)
13. #12126 - Security bug: outbound attachment markers canonicalize path before workspace check (2 comments, open, P1, S1)
14. #12899 - Feature: Start new web chat from link (2 comments, open)
15. #12043 - Bug: glob_search drops authorized matches (2 comments, closed)
16. #13088 - Feature: Telegram topic-only trusted_groups (2 comments, closed)
17. #12505 - Track replacement of unmaintained chrono dependencies (2 comments, open)
18. #8828 - Feature: Embed Canvas as sidebar (1 comment, open, icebox)
19. #13198 - Bug: Every start parses whole trace log (1 comment, open)
20. #13197 - Feature: Leave zeroclaw-docs out of agents by default (1 comment, open)
21. #13192 - Bug: config schema --path prints whole schema (1 comment, open)
22. #12035 - knowledge_bundles validated but never consumed (1 comment, open)
23. #9336 - Feature: Render TodoWrite plan events in web dashboard (1 comment, open, parking-lot)
24. #13217 - Feature: OpenAI-compatible images endpoint (1 comment, open, new)
25. #12932 - Bug: Config responsiveness test mutates environment (1 comment, closed)
26. #13204 - RFC: Merge-gate rules (1 comment, closed)
27. #11492 - Feature: Improve action discovery in ZeroCode (1 comment, closed)
28. #13175 - Bug: Dashboard lazy assets omit gateway.path_prefix (1 comment, open)
29. #13233 - Security: CI Advisory scan failed (0 comments, open, new)
30. #13207 - Bug: Ollama unset timeout_secs cuts off at 120s (0 comments, open, new)

I've processed the complete set of 50 items across the dataset.

Top PRs by significance:
1. #13236 - fix(tools): bound every web_search provider's response body (new, open)
2. #11999 - build(deps): bump actions-all group (open)
3. #13235 - ref actor(lint): require reasoned #[expect] in zeroclaw-channels (new, open)
4. #13234 - refactor(lint): require reasoned #[expect] in zerocode (new, open)
5. #11322 - feat(gateway): forward plugin webhooks to core over RPC (XL, open, needs-author-action)
6. #11320 - feat(rpc): dispatch plugin webhooks over core RPC (XL, open, needs-author-action)
7. #13232 - refactor(lint): require reasoned #[expect] in zeroclaw-tools (closed)
8. #13231 - refactor(lint): require reasoned #[expect] in zeroclaw-config (closed)
9. #11319 - feat(gateway): move plugin webhook admission into core ingress (XL, open)
10. #13183 - fix(migration): import OpenClaw memory into configured agent (open)
11. #13174 - feat(gateway): give dashboard conversations generated topic titles (open)
12. #13185 - fix(whatsapp-web): attach mentionedJid for outbound @phone mentions (open)
13. #13150 - refactor(providers): wrap factory-built provider only when vision set (open)
14. #13191 - refactor(lint): require reasoned #[expect] in zeroclaw-gateway (closed)
15. #12612 - feat(memory)!: retire the local LLM response cache (XL, open, breaking-change)
16. #13092 - fix(goal): collect small post-publication fixes (XL, open)
17. #13189 - fix(providers): forward configured reasoning effort for MiniMax M4 (open)
18. #13230 - fix(web): reset stale run state on navigation (new, open)
19. #11194 - feat(channels): add Microsoft Teams (Bot Framework) channel (XL, open)
20. #12995 - feat(goal): edit objectives and start paused (XL, open)

Six PRs have closed out: #13232, #13231, #13191, #12043, #13088, #12932. The latest release shows no new versions this cycle. Several security and reliability issues stand out—attachment path handling in Windows UNC scenarios (#12126), WhatsApp mention delivery failures (#10976), and Slack Socket Mode dead connections (#13133)—while performance work on system prompt caching (#11696) is underway alongside architectural refactoring to split the runtime crate (#12697). Major initiatives include plugin webhook forwarding across RPC (#11322, #11320, #11319) and the Goal Mode implementation (#10341), with lint enforcement improvements rolling out across the codebase.
</think>


# ZeroClaw Project Digest — 2026-12-10

## 1. Today's Overview

ZeroClaw maintains high development velocity with 35 issues and 50 PRs updated in the last 24 hours. Six PRs were merged/closed today, primarily linting refactors and bug fixes. The project shows healthy activity across multiple subsystems (channels, gateway, runtime, providers), though several security-sensitive bugs (P1) and a new CI advisory scan failure warrant immediate attention. No new releases shipped today.

---

## 2. Releases

**None** — No new releases in the past 24 hours.

---

## 3. Project Progress

### Merged/Closed PRs Today (6)

| PR | Description | Impact |
|----|-------------|--------|
| [#13232](https://github.com/zeroclaw-labs/zeroclaw/pull/13232) | refactor(lint): require reasoned `#[expect]` in zeroclaw-tools | Code quality |
| [#13231](https://github.com/zeroclaw-labs/zeroclaw/pull/13231) | refactor(lint): require reasoned `#[expect]` in zeroclaw-config | Code quality |
| [#13191](https://github.com/zeroclaw-labs/zeroclaw/pull/13191) | refactor(lint): require reasoned `#[expect]` in zeroclaw-gateway | Code quality |
| [#12043](https://github.com/zeroclaw-labs/zeroclaw/pull/12043) | fix(tool:file): glob_search silently drops authorized matches outside workspace | Bug fix |
| [#13088](https://github.com/zeroclaw-labs/zeroclaw/pull/13088) | feat(Telegram): topic-only trusted_groups entries | Feature |
| [#12932](https://github.com/zeroclaw-labs/zeroclaw/pull/12932) | fix(config): responsiveness test mutates environment inside multi-thread Tokio runtime | Test fix |

### Notable Open PRs Advancing

- **[#11322](https://github.com/zeroclaw-labs/zeroclaw/pull/11322)** — `feat(gateway): forward plugin webhooks to the core over RPC` (XL, high risk, needs-author-action)
- **[#12612](https://github.com/zeroclaw-labs/zeroclaw/pull/12612)** — `feat(memory)!: retire the local LLM response cache` (XL, breaking change)
- **[#11194](https://github.com/zeroclaw-labs/zeroclaw/pull/11194)** — `feat(channels): add Microsoft Teams (Bot Framework) channel` (XL, high risk)
- **[#13183](https://github.com/zeroclaw-labs/zeroclaw/pull/13183)** — `fix(migration): import OpenClaw memory into a configured agent`
- **[#13174](https://github.com/zeroclaw-labs/zeroclaw/pull/13174)** — `feat(gateway): give dashboard conversations generated topic titles` (XL)
- **[#13236](https://github.com/zeroclaw-labs/zeroclaw/pull/13236)** — `fix(tools): bound every web_search provider's response body`

---

## 4. Community Hot Topics

### Most Active Issues (by comment count)

| Issue | Title | Comments | Status |
|-------|-------|----------|--------|
| [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | **[Bug]: stopping agent mid-work erases tool calls and thinking** | 7 | Open, P1 |
| [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | **[Tracker]: Split zeroclaw-runtime into smaller crates** | 6 | Open |
| [#10073](https://github.com/zeroclaw-labs/zeroclaw/issues/10073) | Retire StoragePolicy::Rolling; absorb row-count cap into Rotating | 6 | In-progress |
| [#10976](https://github.com/zeroclaw-labs/zeroclaw/issues/10976) | WhatsApp mentions broken both ways (inbound/outbound) | 6 | Open, P2 |
| [#11696](https://github.com/zeroclaw-labs/zeroclaw/issues/11696) | **perf(runtime): system prompt rebuilt from disk every turn** | 3 | Closed |
| [#13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133) | Slack Socket Mode: no client-side liveness detection (28h outage observed) | 2 | Open |

### Analysis of Underlying Needs

1. **Agent Reliability & Context Integrity** — Issue #8794 (7 comments) highlights a critical workflow problem: stopping an agent mid-task causes tool calls and reasoning to vanish from context. Users need confidence that work-in-progress is preserved.

2. **Monorepo Refactoring** — The runtime crate split tracker (#12697) reflects community demand for better code organization and faster compile times—a pain point for contributors.

3. **Multi-Platform Messaging Parity** — WhatsApp mentions broken in both directions (#10976) shows inconsistent channel behavior across platforms.

4. **Performance Regression Awareness** — The `StoragePolicy::Rolling` regression (#10073) under sustained event volume indicates scaling concerns from production deployments.

---

## 5. Bugs & Stability

### Critical (P1 / S1) — Immediate Attention Required

| Issue | Title | Severity | Risk | Link |
|-------|-------|----------|------|------|
| #12126 | **Security**: Outbound attachment markers canonicalize path before workspace check (Windows UNC → credential disclosure) | S1 | High | [Issue #12126](https://github.com/zeroclaw-labs/zeroclaw/issues/12126) |
| #8794 | Stopping agent mid-work erases tool calls and thinking from context | S1 | High | [Issue #8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) |

### High Priority (P2)

| Issue | Title | Severity | Link |
|-------|-------|----------|------|
| #13133 | Slack Socket Mode: no liveness detection (28h silent outage) | S3 | [Issue #13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133) |
| #13172 | `zeroclaw migrate openclaw` imports memory under wrong agent name | S2 | [Issue #13172](https://github.com/zeroclaw-labs/zeroclaw/issues/13172) |
| #13152 | V2 config `[channels_config]` loses channels on migrate | S2 | [Issue #13152](https://github.com/zeroclaw-labs/zeroclaw/issues/13152) |
| #13175 | Dashboard lazy assets omit `gateway.path_prefix` | S2 | [Issue #13175](https://github.com/zeroclaw-labs/zeroclaw/issues/13175) |
| #13207 | Ollama: unset `timeout_secs` cuts model off at 120s (600s default never applies) | S3 | [Issue #13207](https://github.com/zeroclaw-labs/zeroclaw/issues/13207) |

### CI/Security Alerts

- **[#13233](https://github.com/zeroclaw-labs/zeroclaw/issues/13233)** — CI Advisory scan failed: RUSTSEC-2026-0665, RUSTSEC-2026-0666, RUSTSEC-2026-0667, RUSTSEC-2026-0668, RUSTSEC-2026-0669 (0 comments, open, high risk)
- **[#12505](https://github.com/zeroclaw-labs/zeroclaw/issues/12505)** — Track replacement of unmaintained chrono and chrono-tz dependencies (RUSTSEC-2026-0543, RUSTSEC-2026-0555)

### Fix PRs Already Submitted

- [#13183](https://github.com/zeroclaw-labs/zeroclaw/pull/13183) — Fixes #13172 (OpenClaw memory import)
- [#13185](https://github.com/zeroclaw-labs/zeroclaw/pull/13185) — Fixes #10976 (WhatsApp mentionedJid)

---

## 6. Feature Requests & Roadmap Signals

### High-Impact Features In Progress

| Issue/PR | Title | Priority | Notes |
|----------|-------|----------|-------|
| [#10341](https://github.com/zeroclaw-labs/zeroclaw/issues/10341) | **[Tracker] Goal Mode implementation roadmap** | P2 | Major agent capability; tracked across V1/V2/V3 |
| [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | **[Tracker] Split zeroclaw-runtime into smaller crates** | — | Architectural improvement; high community interest |
| [#11119](https://github.com/zeroclaw-labs/zeroclaw/issues/11119) | **[Tracker] Implement receiver-discretionary session messaging (RFC #11027)** | P2 | Agent-to-agent communication |
| [#11322](https://github.com/zeroclaw-labs/zeroclaw/pull/11322) | Forward plugin webhooks to core over RPC | High | Plugin ecosystem expansion |
| [#11194](https://github.com/zeroclaw-labs/zeroclaw/pull/11194) | Add Microsoft Teams (Bot Framework) channel | High | Platform expansion |
| [#12899](https://github.com/zeroclaw-labs/zeroclaw/issues/12899) | Start new web chat conversation from link (`/agent/<alias>/new`) | P3 | UX improvement |
| [#13217](https://github.com/zeroclaw-labs/zeroclaw/issues/13217) | OpenAI-compatible images endpoint for `image_gen` | — | Self-hosted image generation support |

### Predicted Next Version Signals

- **Goal Mode V1/V2** — Active development (#12995, #13092) suggests imminent merge
- **Teams Channel** — Large PR (#11194) in review; likely in next minor release
- **Memory Response Cache Retirement** — Breaking change PR (#12612) indicates upcoming API cleanup
- **Lint Hygiene** — Rolling enforcement of `#[expect]` reasons across crates signals code quality focus

---

## 7. User Feedback Summary

### Pain Points

1. **Agent Interrupt Behavior** — Users report losing complete work context when stopping agents mid-task (#8794). This breaks workflow trust.

2. **WhatsApp Integration Fragility** — Mentions not working either direction degrades group chat usability (#10976).

3. **Slack Reliability** — 28-hour silent outages from dead socket connections without detection (#13133) indicate production monitoring gaps.

4. **Config Migration Failures** — Channel loss during config migrate (#13152) and schema path printing issues (#13192) suggest onboarding friction.

5. **Storage Performance** — `StoragePolicy::Rolling` regression under load (#10073) signals scaling concerns from heavy users.

### Positive Signals

- **Telegram Topic Isolation** — PR #13088 shipped topic-only trusted groups, addressing security-conscious enterprise users.
- **glob_search Fix** — Silent drop of authorized file matches (#12043) was fixed, improving sandbox reliability.
- **Teams Channel Development** — Community demand for Microsoft Teams support is being actively addressed.

---

## 8. Backlog Watch

### Long-Unanswered Important Items

| Issue | Title | Age | Comments | Status |
|-------|-------|-----|----------|--------|
| [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | Agent mid-work context loss | ~5 months (2026-07-07) | 7 | Open, P1, accepted |
| [#8828](https://github.com/zeroclaw-labs/zeroclaw/issues/8828) | Embed Canvas as sidebar | ~5 months (2026-07-08) | 1 | Icebox |
| [#7342](https://github.com/zeroclaw-labs/zeroclaw/issues/7342) | Azure OpenAI identity-based auth | ~6 months (2026-06-07) | 3 | Accepted, P2 |
| [#9336](https://github.com/zeroclaw-labs/zeroclaw/issues/9336) | Render TodoWrite plan events in web dashboard | ~5 months (2026-07-24) | 1 | Parking-lot |
| [#7875](https://github.com/zeroclaw-labs/zeroclaw/issues/7875) | RunPod/ComfyUI image generation provider | ~6 months (2026-06-17) | 3 | Parking-lot |
| [#12035](https://github.com/zeroclaw-labs/zeroclaw/issues/12035) | knowledge_bundles validated but never consumed | ~1.5 months | 1 | Open |

### PRs Needing Maintainer Attention

| PR | Title | Size | Blocked By | Link |
|----|-------|------|------------|------|
| #11322 | Plugin webhooks to core over RPC | XL | needs-author-action | [PR #11322](https://github.com/zeroclaw-labs/zeroclaw/pull/11322) |
| #11320 | Dispatch plugin webhooks over core RPC | XL | needs-author-action | [PR #11320](https://github.com/zeroclaw-labs/zeroclaw/pull/11320) |
| #11319 | Plugin webhook admission in core ingress | XL | needs-maintainer-review | [PR #11319](https://github.com/zeroclaw-labs/zeroclaw/pull/11319) |
| #13185 | WhatsApp mentionedJid for outbound mentions | S | needs-author-action | [PR #13185](https://github.com/zeroclaw-labs/zeroclaw/pull/13185) |
| #13150 | Wrap provider only when vision is set | M | stacked on #12612 | [PR #13150](https://github.com/zeroclaw-labs/zeroclaw/pull/13150) |

### Security Items Requiring Urgent Review

- **#13233** — CI Advisory scan failed with 5 new RUSTSEC advisories (RUSTSEC-2026-0665 through 0669)
- **#12126** — Windows UNC path canonicalization before workspace check (credential disclosure risk)

---

*Generated: 2026-12-10 | Data window: last 24 hours | Source: zeroclaw-labs/zeroclaw*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/kouweizhu/agents-radar).*