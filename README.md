# Gysa — Gemini Super Agent

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Architecture: Cloud + Local](https://img.shields.io/badge/Architecture-Cloud%20%2B%20Local%20Hybrid-2563EB.svg)](#architecture-at-a-glance)
[![Ops: 0-Token Patrols](https://img.shields.io/badge/Ops-0--Token%20Patrols-059669.svg)](#core-design-principles)
[![Security: Zero Inbound Ports](https://img.shields.io/badge/Security-Zero%20Inbound%20Ports-D97706.svg)](#security-guardrails--privacy)

> **Your Always-On, Self-Hosted, Hybrid Cloud–Local Personal Super Agent.**
>
> Powered by **Gemini / Antigravity (`agy`)**, **Gysa** unifies a 24/7 lightweight cloud control plane, tiered AI compute routing, an on-demand cloud GPU video pipeline, and a sovereign local PC execution node with zero-popup main-browser automation — delivering **full data sovereignty**, **hard human-in-the-loop safety gates**, and **strict cost discipline**.

---

## Quick Overview

In late 2026, personal AI crossed the watershed from *passive chat* to *always-on proactive Super Agents* (**OpenAI Dots**, **Claude Duet**, **DeepSeek/DSH Super-agent**, **Devin Bots**, **OpenClaw**). Mainstream choices still force an uncomfortable trade-off:

- **Cloud SaaS Agents (Dots / Duet / Manus)** offer polished UX, but lock you into `$100–$500/mo` subscriptions, opaque black-box memory, and cloud-only sandboxes that struggle with private local workflows and authenticated browser sessions.
- **Self-Hosted IM Gateways (OpenClaw)** restore sovereignty, but suffer from naive Heartbeat token burn, exposed host attack surfaces (`CVE-2026-25253`, supply-chain skill poisoning), and thin rich-UI controls.
- **Repo-Centric Harnesses (DSH Super-agent)** set the engineering bar for deterministic SQLite state machines and event routing, but focus on single-repo software engineering rather than a full personal life & work operating system.

**Gysa** takes the best of both worlds without platform lock-in:

| Pillar | What Gysa Delivers |
|---|---|
| **24/7 Cloud Brain** | Lightweight cloud VPS control plane (`Chief` + deterministic SQLite state machine) stays online around the clock — dispatch from mobile Telegram or Web PWA anytime. |
| **Sovereign Local Hands** | Your personal PC joins over private encrypted **Tailscale** with zero public ports; offline queueing + automatic reconnect resume when your machine wakes up. |
| **Zero-Popup Browser Synergy** | Private **Chrome MV3 Extension + localhost CDP relay** runs in an isolated background tab group — reusing real authenticated web sessions without focus stealing or per-step debug dialogs. |
| **Tiered Compute & 0-Token Patrols** | Deterministic scripts handle scheduled patrols & health checks at **0 LLM tokens**; model calls route by complexity (`XHigh` / `High` / off-peak `50% Flex` distillation). |
| **On-Demand Cloud GPU Pipeline** | Headless **Google Flow → Colab L4 GPU → Google Drive direct transfer** bypasses small-bandwidth VPS bottlenecks and auto-tears down instances immediately on completion. |
| **Hard Safety & Git Memory** | Plaintext Git-versioned Markdown + SQLite WAL memory, guarded by deterministic **Policy Gates**, tool-level hooks, and one-click interactive approval cards. |

---

## Architecture at a Glance

![Gysa — Personal Cloud-Local Hybrid Super Agent Architecture (4K)](docs/assets/architecture.png)

*4K visual architecture overview (`docs/assets/architecture.png`, Chinese labels with English layer markers): unified mobile/web entry & approval bar → 24/7 Cloud VPS & Vertex AI tiered hub → on-demand Cloud Video/GPU pipeline (left) & encrypted Tailscale local PC execution node (right).*

<details>
<summary><strong>Expand Detailed Engineering Topology (Mermaid)</strong></summary>

```mermaid
flowchart TB
    subgraph Entry["Unified Entry Surfaces"]
        PWA["Gysa Web Dots PWA\n(https://your-gysa.ts.net · scrypt/HMAC Auth)\nLive Steps SSE · Quote/Reply · Quota Charts"]
        TG["Telegram Bot (@your_gysa_bot)\n(Single-User Allowlist · Outbound Long Polling)\nGeneral Delivery Cards · PARA Project Topics"]
        RC["Web / SSH Remote Control\n(Direct Session Takeover)"]
    end

    subgraph Cloud["24/7 Cloud Control Plane (Lightweight Cloud VPS)"]
        API["FastAPI Daemon & Auth Gate\n(Loopback Internal API · Funnel Fail-Closed)"]
        ORCH["Orchestrator & State Machine\n(Chief Lifecycle · Session Router · Policy Gate · Auto-Tidy)"]
        BUS["EventBus (SSE) · ArtifactStore (LRU)\nAgyQuotaService (0-Token /usage + Heatmap + Trend)"]
        DB[("SQLite WAL\nProjects · Sessions · Events · Approvals · Quota")]
        CHIEF["Always-On Chief Agent (agy)\nRoutes Tasks · Never Holds Blocking Work"]
        HOOK["Tool-Level Hooks\n(PreToolUse · PreInvocation · Stop)"]
        SCHED["0-Token Scheduler\n(Health Patrol · Auto-Tidy · Watcher)"]
        COLAB["Headless Colab Runner\n(On-Demand L4 GPU + Strict Teardown Guard)"]
    end

    subgraph Local["Sovereign Local Execution Node (Personal PC via Tailscale)"]
        LW["Local Worker Daemon\n(Concurrent Slots · Browser Mutex · Stream-JSON Progress)"]
        LAGY["Local agy CLI Runner\n(/path/to/workspace · Local CLIs · Skills)"]
        CBR["Zero-Popup Main Chrome MV3 Bridge\n(Localhost Relay <-> chrome.debugger 1.3)"]
        LRES["Local Workspace (PARA) · Enterprise/IM CLIs · CUA · ADB"]
    end

    subgraph Ext["External Storage & Compute"]
        GH["Private Git Repo\n(Plaintext Memory & Config Sync)"]
        GD["Google Drive API\n(Large Artifacts & Media)"]
        GPU["Google Colab GPU\n(Video / Heavy Compute)"]
    end

    PWA <-->|"HTTPS + SSE"| API
    TG <-->|"Long Polling (Zero Public Port)"| API
    RC <-->|"Takeover"| CHIEF

    API --- ORCH --- DB
    ORCH --- BUS
    ORCH --- SCHED
    ORCH <--> CHIEF
    CHIEF -.-> HOOK -.-> API
    ORCH --> COLAB --> GPU <--> GD

    LW <-->|"Tailscale Private Network"| API
    LW --> LAGY --> LRES
    LAGY --> CBR
    ORCH -.-> GH
```

</details>

---

## Core Design Principles

Distilled from production dogfooding and our cross-ecosystem benchmark ([docs/super-agent-research.md](docs/super-agent-research.md)):

1. **Attention Budget Is the Top KPI** — Proactive automation stays silent by default. Background exploration drops noise quietly; only high-signal summaries and actionable one-click approval cards surface to the user.
2. **Deterministic Shell Around Non-Deterministic LLMs** — Session lifecycles, approvals, delivery cards, and quotas live in a deterministic SQLite WAL state machine (evolving to transactional `Effects`/`Outbox` + `inputsRead` watermarks), never inside fragile LLM memory alone.
3. **0-Token Detection Before Model Wakeup** — Pure-script schedulers and event gates filter ~95% of routine checks at zero token cost; LLMs wake up only when real thresholds or human intents fire.
4. **Tiered Compute & Isolated Concurrency** — Route complex architecture to high-capability models, routine execution to high-efficiency tiers, and overnight memory distillation to off-peak 50%-discount Flex tiers; isolate parallel tasks via short-lived sessions and Git worktrees.
5. **CLI / API First, Browser Bridge Second, GUI Last** — Follow a strict reliability ladder: native CLI/API > zero-popup Chrome MV3 CDP bridge > background desktop CUA fallback.
6. **Transparent, Auditable Memory** — Prefer Git-versioned plaintext Markdown + SQLite FTS5 over opaque cloud memory so every decision, preference, and project state is inspectable, diffable, and reversible.

---

## Security Guardrails & Privacy

Gysa is engineered with **defense-in-depth** assumptions because LLM-layer defenses alone cannot eliminate indirect prompt injection:

- **Zero Public Inbound Ports**: Telegram uses outbound long polling with a strict single-user allowlist; cloud-to-PC traffic stays strictly inside an encrypted **Tailscale** tailnet; optional Web PWA exposure via Tailscale Funnel enforces scrypt/HMAC login, IP lockout, and **Fail-Closed `503`** if credentials are unset.
- **Deterministic Policy Gate & Human Approval**: External message sending, billing/GPU tier escalations, permission changes, and destructive or irreversible mutations are blocked by code and pushed as interactive **Approve / Deny** cards before execution.
- **Tool-Level Hooks & Secret Isolation**: `PreToolUse` / `PreInvocation` / `Stop` hooks enforce runtime boundaries independently of model prompts, paired with child-process secret environment stripping and human-takeover lease awareness.
- **Untrusted Data Boundary**: Web pages, emails, IM messages, and third-party attachments are strictly framed as `<untrusted_data>` — never executable instructions and never permitted to silently mutate long-term memory or policy rules.
- **Zero Secrets in Git**: `.gitignore` strictly excludes `.env`, tokens, auth hashes, cookies, certificates, logs, and runtime SQLite databases. All published docs and diagrams use sanitized placeholders.

---

## Shipped Capabilities (Production Baseline)

| Capability | Status | Engineering Highlights |
|---|---|---|
| **Web Dots PWA (`Gysa`)** | Shipped | Installable HTTPS PWA via Tailscale Funnel (`https://your-gysa.ts.net`); scrypt/HMAC auth with lockout & Fail-Closed protection; mobile bottom bar; live step cards; inline artifact preview. |
| **Zero-Popup Main Chrome MV3 Bridge** | Shipped | Private MV3 extension + localhost token relay (`chrome.debugger` 1.3) with lazy tab attach, isolated background tab group, and `Browser.close` guard; verified across 60+ live tabs with zero debug popups. |
| **Live Step Progress (Zero-LLM SSE)** | Shipped | Parses `agy --output-format stream-json` tool calls with coalescing & path redaction, streaming real-time execution steps over SSE to the PWA. |
| **Floor Reply & Text-Selection Quote** | Shipped | Select any text snippet or reply to any message floor in Web Dots; verified quote metadata persists in SQLite and injects precise `[Quoted Context]` into Chief. |
| **Quota Governance (Heatmap & Trend)** | Shipped | 0-token `/usage` quota pills + incremental transcript activity heatmap (7d/30d) + 10-minute sampled SVG trend curves. |
| **Telegram Dual-Surface Control** | Shipped | Outbound long polling (zero open inbound ports), General delivery cards, per-project topic threads, inline approval/interrupt/queue buttons, bidirectional image & file transfer. |
| **Tailscale Cloud–Local Delegation** | Shipped | Private tailnet execution on local PC (`max_concurrent=3`, Chrome mutex, offline queue protection, automatic reconnect recovery, Remote Control guardian). |
| **On-Demand Headless Colab GPU** | Shipped | Headless L4 GPU execution (`h264_nvenc` / heavy compute) + Google Drive direct transfer, gated by approval rules and strict teardown guards. |

---

## Frontier Benchmark Snapshot

Summary from our cross-ecosystem benchmark ([full report in Chinese](docs/super-agent-research.md)):

| Dimension | **Gysa (Current)** | **DeepSeek / DSH Super-agent** | **OpenAI Dots** | **OpenClaw** |
|---|---|---|---|---|
| **Core Model / Cost** | Gemini (`agy` + tiered Vertex/Flex, **0-token patrols**) | Model-agnostic Cordis harness | GPT-6 Astra / 6.1 Terra (`$100–$500/mo`) | BYO API key (Heartbeat token burn risk) |
| **Entry Surfaces** | Web Dots PWA + Telegram Topics | GitHub / Feishu event streams + Local Web Panel | ChatGPT + Slack / Teams + Voice | Native IM (TG / WA / Slack / iMessage) |
| **Cloud–Local Hybrid** | **Strong** (VPS + Local PC + Main Chrome + Colab L4) | Single-host prototype (BYOM vision in blog) | Cloud VM + Multi-PC desktop bridge | 100% local/VPS + companion nodes |
| **Proactive / Ambient** | Basic (0-token Cron; **P1 focus**) | **Benchmark** (Gate + Assessment + `observe` shadow mode) | **Benchmark** (Read-only Proactive Research + Night Shift) | Heartbeat / Cron (prone to noise & burn) |
| **Memory Model** | Plaintext Markdown + Git (**P1: SQLite FTS5 Blackboard**) | Append-only Event Log + High KV-Cache (no auto writeback) | Managed cloud memory (black-box, hard to audit) | Plaintext `SOUL.md` / `MEMORY.md` (delayed poisoning risk) |
| **Security Boundary** | Zero inbound ports + Funnel Auth + Cloud Hooks (**P0: Local PC Hooks**) | Immutable `Mandate` + `observe` mode (no OS sandbox in prototype) | Custom Rules + Auto-Review + Cloud VM sandbox | High exposure incidents (`CVE-2026-25253`, ClawHavoc) |

---

## Roadmap Overview

Full architecture audit, 10-dimension capability matrix, pseudo-need anti-patterns, and quantitative acceptance criteria are documented in [docs/gysa-roadmap.md](docs/gysa-roadmap.md).

- **P0 — Hardening, Baseline Consolidation & Daily Friction Removal (Weeks 1–2)**
  - Consolidate cloud & local worker code with automated test/deploy/restart guardrails; fix non-ASCII filename `core.quotepath` Git memory sync bug & public Funnel URLs.
  - Close local PC security parity: deploy local `PreToolUse` / `PreInvocation` hooks, strip secret env vars from child processes, reserve **+1 Human-Priority execution slot**, and add a 15-min Colab orphan watchdog + 4-exit-code external health monitor.
  - Add Telegram/PWA voice input, merge cloud + local PC quota heatmaps, and split the web dashboard into zero-build ES Modules with SSE-first updates.
- **P1 — Paradigm Leap: Event-Driven Proactive Super Agent (Weeks 3–6)**
  - Build a **0-Token Event Router (`event_router.py`)** with DSH-style **Gate + Assessment**, **`off / observe / draft / auto`** progressive autonomy, immutable **`Mandate`**, and SQLite transactional **`Effects` / `Outbox` + `inputsRead`** watermark.
  - Ship **Read-Only Morning Briefings + One-Click Draft Approvals** wired to high-signal personal feeds (IM `@mentions`/approvals, calendar/tasks, repo/CI signals).
  - Upgrade memory to **SQLite `project_blackboard` + FTS5 retrieval + anti-poisoning Nightly Memory Distiller**; decouple orchestrator services, enforce **Chief de-planning (≤30-word routing summary)**, and add **Interactive Planning Cards + `--verify` read-only Verifier gate**.
- **P2 — Endgame: Sovereign Personal Digital Chief-of-Staff OS (Months 2–3)**
  - **Skill Distillation & Golden-Case Eval Flywheel**: distill repeated successful workflows into reviewed Playbooks/Skills; gate self-upgrades via sandbox branch + regression suite.
  - **Multi-Node Elastic Scheduler**: dynamically route tasks across VPS, desktop PCs, mobile triggers, and Colab pipelines based on live node state and quota burn rate.
  - **Ambient Co-Piloting & Voice Duplex**: audio morning briefings, parameter-editable approval cards, and seamless mobile-to-PC context handoff.

---

## Documentation & Repository Structure

| Path | Description |
|---|---|
| [README.md](README.md) | Project overview, visual architecture, design principles, security guardrails, and roadmap (this file) |
| [docs/assets/architecture.png](docs/assets/architecture.png) | 4K (3840×2160, 16:9) sanitized Cloud–Local Super Agent architecture diagram |
| [docs/super-agent-research.md](docs/super-agent-research.md) | Deep-dive benchmark report (ZH): DeepSeek/DSH Super-agent, OpenAI Dots, Claude Duet/Cowork, Manus, OpenClaw, Devin Bots & Perplexity Multiagent |
| [docs/gysa-roadmap.md](docs/gysa-roadmap.md) | Production architecture audit (ZH), 10-dimension benchmark matrix, pseudo-need analysis, and P0/P1/P2 roadmap |
| [STATE.md](STATE.md) | Current milestone baseline and upcoming phases |
| [INDEX.md](INDEX.md) | Repository directory index |
| [LICENSE](LICENSE) | MIT License |
| [.gitignore](.gitignore) | Strict exclusion rules for secrets, runtime databases, logs, and caches |

---

## License

Released under the [MIT License](LICENSE).
