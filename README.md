# Gysa — Gemini Super Agent

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Architecture: Cloud + PC + Mobile](https://img.shields.io/badge/Architecture-Cloud%20%2B%20PC%20%2B%20Mobile%20Triad-2563EB.svg)](#architecture-at-a-glance)
[![Ops: 0-Token Patrols](https://img.shields.io/badge/Ops-0--Token%20Patrols-059669.svg)](#core-design-principles)
[![Security: Zero Inbound Ports](https://img.shields.io/badge/Security-Zero%20Inbound%20Ports-D97706.svg)](#security-guardrails--privacy)
[![Tests: 432 Passing](https://img.shields.io/badge/Production%20Baseline-432%20Tests%20Passing-10B981.svg)](#shipped-capabilities-2026-11-29-v2-production-baseline)

> **Your Always-On, Self-Hosted, Cloud + Desktop + Mobile Personal Super Agent.**
>
> Powered by **Gemini / Antigravity (`agy`)**, **Gysa** unifies a 24/7 lightweight cloud control plane, dual-pool tiered compute routing, an on-demand cloud GPU pipeline, a sovereign local PC execution node with zero-popup main-browser synergy, and a rootless wireless mobile virtual display — delivering **full data sovereignty**, **three-tier Fail-Closed safety gates + physical read-only locks**, and **strict cost discipline**.

> **Repository Scope & Build-in-Public Note**
> This MIT repository serves as Gysa's **public architecture showcase, cross-ecosystem research benchmark, and sanitized engineering roadmap** (4K 5-layer diagram, benchmark reports, and upcoming decoupled templates). The live ~65.5k-LOC personal production daemon tightly coupled to private workflows is intentionally kept private for security and OPSEC; reusable sanitized modules (such as the 3-Tier Fail-Closed Policy Gate ruleset and Colab zero-leak teardown guard) are released progressively alongside our Build-in-Public series.

---

## Quick Overview

In late 2026, personal AI crossed the watershed from *passive chat* to *always-on proactive Super Agents*. Mainstream choices still force an uncomfortable trade-off:

- **Commercial Cloud SaaS Agents** offer polished UX, but lock you into `$100–$500/mo` subscriptions, opaque black-box memory, and cloud-only sandboxes that struggle to reuse private local workspaces and authenticated desktop sessions.
- **Publicly Exposed Self-Hosted Gateways** restore ownership, but suffer from naive Heartbeat token burn, exposed host attack surfaces, and thin rich-UI controls.
- **Repo-Centric Harnesses** set the engineering bar for deterministic SQLite state machines and event routing, but focus on single-repo software engineering rather than a full personal life & work operating system.

**Gysa** combines deterministic engineering discipline with a cloud–desktop–mobile triad without platform lock-in:

| Pillar | What Gysa Delivers |
|---|---|
| **Self-Hosted Web PWA + Push & FTS5** | Pure self-hosted HTTPS PWA over zero public inbound ports — rate-limited scrypt/HMAC Fail-Closed auth, SSE foreground resync, **native RFC 8291/8292 Web Push** lock-screen alerts, and **SQLite FTS5 `Ctrl+K`** millisecond floor-jump search. |
| **24/7 Deterministic Cloud Brain** | Lightweight cloud VPS control plane (`Chief` + **30-table SQLite WAL** state machine + transactional Outbox) stays online around the clock with `git worktree` isolated concurrency and **native `--after` / `--wake-chief-on-done` 0-token session chaining**. |
| **Sovereign Local PC & Mobile Virtual Display** | Your personal PC joins over an end-to-end encrypted private mesh (4 concurrent slots, zero-popup **60+ tab Chrome MV3 bridge**); your Android phone connects wirelessly and rootlessly via open-source **Agent-VScreen 2.0.1** isolated `VirtualDisplay` without stealing main-screen focus. |
| **3-Tier Fail-Closed Safety & Physical Read-Only Lock** | **Layer 1** minimal zero-exemption command redlines (non-renewable) → **Layer 2** context routing & **`--read-only` triple-point physical hook lock** + **15m/10-use session-scoped grants** → **Layer 3** 0.5x async semantic review (timeout/429/low-confidence `<0.85`/untrusted steering fails closed to human approval). |
| **Dual-Pool Tiered Compute & On-Demand GPU** | **0-token patrols** filter ~95% of routine checks; **automatic dual-pool load balancing** offloads routine sub-sessions when primary weekly quota `<35%` and backup `≥20%`; off-peak **0.5x async batch** handles anti-pollution memory distillation; headless **Colab L4 + Drive direct transfer** enforces `try/finally` `Active: 0` teardown. |
| **Auditable Plaintext Git Memory** | Plaintext Git-versioned Markdown + SQLite `project_blackboard` + `<untrusted_data>` boundary cleaning, with 02:30 anti-pollution nightly distillation (`skipped_empty` zero-noise) and 03:00 read-only daily reviews & 3-node tool version drift watches. |

---

## Architecture at a Glance

![Gysa — Personal Cloud-PC-Mobile Super Agent 5-Layer Architecture (4K v2 Dark Edition)](docs/assets/architecture.png)

*4K v2 dark-mode visual architecture overview (`docs/assets/architecture.png`; original v1 light diagram archived at [`docs/assets/architecture_v1_light.png`](docs/assets/architecture_v1_light.png)): Layer 1 pure self-hosted PWA + native Web Push & FTS5 → Layer 2+3 24/7 cloud control plane, 3-tier Fail-Closed Policy Gate & anti-pollution memory → Layer 4 dual-pool compute economics & on-demand GPU pipeline (left) & Layer 5 sovereign local PC + rootless mobile virtual display hands (right).*

<details>
<summary><strong>Expand Detailed Engineering Topology (Mermaid)</strong></summary>

```mermaid
flowchart TB
    subgraph L1["Layer 1: Unified Entry & Reach (Zero Public Inbound Ports)"]
        PWA["Self-Hosted Web PWA Console\n(Zero-Port Encrypted HTTPS · scrypt/HMAC Fail-Closed)\nSSE Resync · GFM Tables · Live Steps"]
        PUSH["Native Web Push & FTS5 Search\n(RFC 8291/8292 Lock-Screen Alerts · Ctrl+K Floor Jump)"]
        SCHED["Approval Bar & 0-Token Schedule Workbench\n(15s Lease Tick · Reminders · Cron · Open-Loops)"]
    end

    subgraph L23["Layer 2+3: 24/7 Cloud Control Plane & Safety/Memory Hub (2C4G VPS)"]
        API["FastAPI Daemon & Auth Gate\n(Loopback Internal API · Fail-Closed 503)"]
        ORCH["Orchestrator & 30-Table SQLite WAL State Machine\n(Chief · Transactional Outbox · git worktree · --after Chaining)"]
        GATE["3-Tier Fail-Closed Policy Gate\n(L1 Hard Redlines · L2 --read-only Lock & 15m Grants · L3 0.5x Semantic Review)"]
        MEM["Plaintext Git + SQLite Blackboard\n(<untrusted_data> Isolation · 02:30 Anti-Pollution Distill · 03:00 Daily Review)"]
    end

    subgraph L4["Layer 4: Tiered Compute Economics & On-Demand GPU"]
        POOL["Dual-Pool Load Balancer & Quota Heatmaps\n(Primary <35% & Backup >=20% Auto Offload)"]
        FLEX["Tiered Models + 0.5x Async Batch (Defer on 429)"]
        GPU["Headless Colab L4 GPU + Cloud Drive Direct\n(try/finally Active: 0 Guard)"]
    end

    subgraph L5["Layer 5: Sovereign Local PC + Mobile Virtual Display Hands"]
        LW["Local PC Execution Node (4 Slots + Local Hooks)\n(Encrypted Private Mesh · Offline Suspension)"]
        CBR["Zero-Popup Main Chrome MV3 Bridge\n(60+ Live Tabs · Isolated Tab Group · Authorized Sessions)"]
        MOB["Mobile Isolated Virtual Display (Agent-VScreen 2.0.1)\n(Rootless · Wireless · Non-Intrusive · Native Isolation & Handoff)"]
    end

    PWA <-->|"HTTPS + SSE"| API
    PUSH <--> API
    SCHED <--> ORCH
    API --- ORCH --- GATE
    ORCH --- MEM
    ORCH <--> POOL
    ORCH <--> FLEX
    ORCH --> GPU
    ORCH <-->|"Encrypted Private Mesh"| LW
    LW --> CBR
    LW <-->|"Encrypted Private LAN"| MOB
```

</details>

---

## Core Design Principles

Distilled from production dogfooding (`65.5k LOC`, `432 passing tests`) and our cross-ecosystem benchmark ([docs/super-agent-research.md](docs/super-agent-research.md)):

1. **Attention Budget Is the Top KPI** — Proactive automation stays silent by default. Empty nightly distillations tag `skipped_empty` with zero noise; only high-signal summaries and actionable approval cards surface to the user.
2. **Deterministic Shell Around Non-Deterministic LLMs** — Session lifecycles, approvals, transactional `Outbox` effects, dependencies (`--after`), and quotas live in a 30-table SQLite WAL state machine, never inside fragile LLM context alone.
3. **0-Token Detection Before Model Wakeup** — Pure-script schedulers (15s lease ticks) and event gates filter ~95% of routine checks at zero token cost; LLMs wake up only when real thresholds or human intents fire.
4. **Tiered Compute & Isolated Concurrency** — Route planning to flagship tiers, routine work to balanced tiers with dual-pool auto-offloading, and overnight distillation/semantic review to 0.5x async tiers (deferring on 429s); isolate parallel edits via short-lived sessions and `git worktree`.
5. **CLI / API First, Browser Bridge Second, GUI / Virtual Display Last** — Follow a strict reliability ladder: native CLI/API > zero-popup Chrome MV3 CDP bridge > desktop CUA & mobile virtual display fallback.
6. **Transparent, Auditable Memory** — Prefer Git-versioned plaintext Markdown + SQLite FTS5 over opaque cloud memory so every decision, preference, and project state is inspectable, diffable, and reversible.

---

## Security Guardrails & Privacy

Gysa is engineered with **defense-in-depth** assumptions because LLM-layer prompts alone cannot guarantee runtime safety:

- **Zero Public Inbound Ports**: Cloud-to-PC and mobile traffic stays inside an end-to-end encrypted private mesh; optional HTTPS PWA exposure enforces rate-limited scrypt/HMAC login and **Fail-Closed `503`** if credentials are unset.
- **3-Tier Fail-Closed Policy Gate & Physical Read-Only Lock**:
  - **Layer 1** blocks destructive deletions, force pushes, outbound messages, sensitive transactions, permission edits, and oversized GPUs deterministically at 0 tokens (permanently non-renewable);
  - **Layer 2** separates natural-language context & read-only negations, paired with **`--read-only` triple-point physical hook locks** (cloud hook + local PC hook + daemon `evaluate_tool_call`) for popup-free exploration, plus **15m / 10-use session-scoped approval grants** that auto-revoke on session close;
  - **Layer 3** runs a 0.5x async semantic second review (15s timeout) where any timeout, rate limit, malformed response, confidence `<0.85`, or risky steering **fails closed to human approval**.
- **Untrusted Data Boundary & Mobile Handoff**: External web pages, emails, and mobile screens are framed as `<untrusted_data>` and blocked from directly mutating long-term memory; mobile automation via Agent-VScreen natively supports sensitive-app isolation and `handoff` takeover back to the main display for credentials/verification.
- **Zero Secrets in Git**: `.gitignore` excludes `.env`, tokens, auth hashes, cookies, certificates, logs, and runtime SQLite databases. All published docs and diagrams use sanitized placeholders.

---

## Shipped Capabilities (2026-11-29 v2 Production Baseline)

| Capability | Status | Engineering Highlights (`65.5k LOC` · `30 SQLite Tables` · `432 Tests Passing`) |
|---|---|---|
| **Self-Hosted Web PWA + Push & FTS5** | Shipped (v2) | Zero public inbound ports with rate-limited scrypt/HMAC Fail-Closed auth; SSE foreground resync; **native RFC 8291/8292 Web Push** lock-screen alerts; **SQLite FTS5 `Ctrl+K` full-history search** with floor jump; XSS-safe GFM tables & 15s-lease 0-token schedule workbench. |
| **3-Tier Fail-Closed Policy Gate & Read-Only Lock** | Shipped (v2) | **Layer 1** minimal zero-exemption command redlines → **Layer 2** context routing, **`--read-only` triple-point physical hook lock** & **15m/10-use session-scoped grants** → **Layer 3 0.5x async semantic review** (Fail-Closed on timeout/429/`<0.85`/untrusted steering). |
| **Cloud + PC + Mobile Triad Execution** | Shipped (v2) | 24/7 lightweight cloud control plane (`git worktree` isolated concurrency + native `--after` / `--wake-chief-on-done` 0-token chaining + decoupled queue/offline self-healing) ↔ **4-slot local PC** (local hooks + 60+ tab zero-popup Main Chrome MV3 bridge reusing authorized sessions) ↔ **Agent-VScreen 2.0.1 mobile virtual display** (rootless, wireless, non-intrusive background display with native isolation & `handoff`). |
| **Dual-Pool Balancing & On-Demand GPU** | Shipped (v2) | 0-token quota heatmaps & 10m trends; **automatic dual-pool load balancing** (offloads routine sub-sessions when primary weekly quota `<35%` and backup `≥20%`, logging `model_route_reason`); off-peak **0.5x async batch** anti-pollution nightly distillation (`skipped_empty`), read-only daily review & 3-node tool version drift watch; headless **Colab L4 + Drive direct transfer** with `try/finally` `Active: 0` guard. |

---

## Frontier Benchmark & Roadmap

- Full cross-ecosystem benchmark (ZH): [docs/super-agent-research.md](docs/super-agent-research.md)
- Production architecture audit (v1 baseline + **2026-11-29 v2 delivery receipt**) & P0/P1/P2 roadmap (ZH): [docs/gysa-roadmap.md](docs/gysa-roadmap.md)

### Upcoming Build-in-Public Releases
- **Sanitized Decoupled Templates**: Progressive extraction of reusable standalone templates (3-Tier Fail-Closed Policy Gate ruleset, Colab `try/finally` zero-leak teardown guard, zero-popup Chrome MV3 bridge guide).
- **Continued Refactoring & P2 Flywheel**: Progressive modularization of monolithic dashboard/orchestrator files, automated Playbook/Skill distillation with golden-case eval regression gates, and voice duplex briefings.

---

## Documentation & Repository Structure

| Path | Description |
|---|---|
| [README.md](README.md) | Project overview, v2 4K visual architecture, design principles, security guardrails, and shipped baseline |
| [docs/assets/architecture.png](docs/assets/architecture.png) | 4K v2 (3840×2160, 16:9) dark-mode sanitized 5-layer Cloud–PC–Mobile architecture diagram |
| [docs/assets/architecture_v1_light.png](docs/assets/architecture_v1_light.png) | Archived v1 (2026-11-27) light-mode 4K architecture diagram for evolution comparison |
| [docs/super-agent-research.md](docs/super-agent-research.md) | Deep-dive benchmark report (ZH) across frontier Super Agent architectures |
| [docs/gysa-roadmap.md](docs/gysa-roadmap.md) | Production architecture audit (v1 → v2 receipt), 10-dimension matrix, pseudo-need analysis, and P0/P1/P2 roadmap |
| [STATE.md](STATE.md) | Current v2 milestone baseline (2026-11-29) and upcoming phases |
| [INDEX.md](INDEX.md) | Repository directory index |
| [LICENSE](LICENSE) | MIT License |
| [.gitignore](.gitignore) | Strict exclusion rules for secrets, runtime databases, logs, and caches |

---

## License

Released under the [MIT License](LICENSE).
