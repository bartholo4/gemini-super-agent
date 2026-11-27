# Gysa — Gemini Super Agent

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **Your Always-On, Self-Hosted, Hybrid Cloud-Local Personal Super Agent.**
>
> Powered by **Gemini / Antigravity (`agy`)**, combining a 24/7 lightweight cloud control plane, zero-popup local desktop & browser automation, on-demand GPU compute, and human-in-the-loop safety gates — with **zero marginal API token bills** and **100% data sovereignty**.

---

## Why Gysa?

In late 2026, personal AI crossed the watershed from *passive chat* to *always-on proactive Super Agents* (**OpenAI Dots**, **Claude Duet**, **DeepSeek/DSH Super-agent**, **Devin Bots**, **OpenClaw**). Yet mainstream solutions leave an unsolved triangle:

- **Cloud SaaS Agents (Dots / Duet / Manus)** deliver polished UX, but lock you into `$100–$500/mo` subscriptions, black-box memory, cloud-only sandboxes that struggle with private/local web logins, and platform lock-in.
- **Self-Hosted IM Gateways (OpenClaw)** restore data sovereignty, but suffer from naive Heartbeat token burn, heavy security maintenance (`CVE-2026-25253`, supply-chain skill poisoning), and weak rich-UI controls.
- **Repo-Centric Harnesses (DSH Super-agent)** pioneer industrial-grade event routing and deterministic SQLite state machines, but target single-repo engineering rather than a full personal life & business operating system.

**Gysa** bridges this gap by unifying:
1. **Zero-Marginal-Cost Economics**: Runs on a lightweight cloud VPS (`e2-medium`, covered by cloud credits) + Google AI Ultra subscription (`agy` CLI) + on-demand Colab L4 GPU — with **0-token deterministic patrols** instead of naive LLM heartbeats.
2. **True Cloud–Local Hybrid Control**: Cloud Brain (`Chief`) stays online 24/7 while securely delegating local file, CLI, and browser tasks to your personal PC over private **Tailscale**.
3. **Zero-Popup Main Browser Automation**: A private **Chrome MV3 Extension + localhost CDP relay** shares your real browser's authenticated sessions without triggering Chrome's remote-debugging authorization dialogs on every step.
4. **Transparent, Git-Versioned Memory & Hard Safety Gates**: Plaintext Markdown + SQLite state instead of opaque cloud memory, guarded by deterministic Policy Gates, tool-level hooks (`PreToolUse`/`PreInvocation`), and interactive approval cards.

---

## System Architecture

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

---

## Shipped Capabilities (Current Production Baseline)

| Capability | Status | Highlights |
|---|---|---|
| **Web Dots PWA (`Gysa`)** | Shipped | Installable HTTPS PWA via Tailscale Funnel (`https://your-gysa.ts.net`); scrypt/HMAC login with lockout & Fail-Closed protection; mobile bottom bar; live step cards; inline artifact preview. |
| **Zero-Popup Main Chrome MV3 Bridge** | Shipped | Private MV3 extension + localhost token relay (`chrome.debugger` 1.3) with lazy tab attach and `Browser.close` guard; verified across 60+ live tabs with zero debug popups. |
| **Live Step Progress (Zero-LLM SSE)** | Shipped | Parses `agy --output-format stream-json` tool calls with coalescing & path redaction, pushing real-time execution steps over SSE to the PWA. |
| **Floor Reply & Text-Selection Quote** | Shipped | Select any text snippet or reply to any floor in Web Dots; verified quote metadata persists in SQLite and injects precise `[Quoted Context]` into Chief. |
| **Quota Governance (Heatmap & Trend)** | Shipped | 0-token `/usage` quota pills + incremental transcript activity heatmap (7d/30d) + 10-minute sampled SVG trend curves. |
| **Telegram Dual-Surface Control** | Shipped | Outbound long polling (no open inbound ports), General delivery cards, per-project topic threads, inline approval/interrupt/queue buttons, bidirectional image & file transfer. |
| **Tailscale Cloud–Local Delegation** | Shipped | Private tailnet execution on local PC (`max_concurrent=3`, Chrome mutex, offline queue protection, automatic reconnect recovery, Remote Control guardian). |
| **On-Demand Headless Colab GPU** | Shipped | Headless L4 GPU execution (`h264_nvenc` / heavy compute) + Google Drive direct transfer, gated by approval rules for high-cost SKUs. |

---

## Frontier Benchmark Snapshot

Summary from our 2026-11-27 cross-ecosystem benchmark ([full report](docs/super-agent-research.md)):

| Dimension | **Gysa (Current)** | **DeepSeek / DSH Super-agent** | **OpenAI Dots** | **OpenClaw** |
|---|---|---|---|---|
| **Core Model / Cost** | Gemini 4 (`agy` Ultra + cloud credit, **$0 marginal API**) | Model-agnostic Cordis harness | GPT-6 Astra / 6.1 Terra (`$100–$500/mo`) | BYO API key (Heartbeat token burn risk) |
| **Entry Surfaces** | Web Dots PWA + Telegram Topics | GitHub / Feishu event streams + Local Web Panel | ChatGPT + Slack / Teams + Voice | Native IM (TG / WA / Slack / iMessage) |
| **Cloud–Local Hybrid** | **Strong** (VPS + Local PC + Main Chrome + Colab L4) | Single-host prototype (BYOM vision in blog) | Cloud VM + Multi-PC desktop bridge | 100% local/VPS + companion nodes |
| **Proactive / Ambient** | Basic (0-token Cron; **P1 focus**) | **Benchmark** (Gate + Assessment + `observe` shadow mode) | **Benchmark** (Read-only Proactive Research + Night Shift) | Heartbeat / Cron (prone to noise & burn) |
| **Memory Model** | Plaintext Markdown + Git (**P1: SQLite FTS5 Blackboard**) | Append-only Event Log + High KV-Cache (no auto memory writeback) | Managed cloud memory (black-box, hard to audit) | Plaintext `SOUL.md` / `MEMORY.md` (vulnerable to delayed poisoning) |
| **Security Boundary** | Zero inbound ports + Funnel Auth + VPS Hooks (**P0: Local PC Hooks**) | Immutable `Mandate` + `observe` mode (no OS sandbox in prototype) | Custom Rules + Auto-Review + Cloud VM sandbox | High exposure incidents (`CVE-2026-25253`, ClawHavoc) |

---

## Roadmap Overview

Detailed architecture, acceptance criteria, and pseudo-need traps are documented in [docs/gysa-roadmap.md](docs/gysa-roadmap.md).

- **P0 — Hardening, Baseline Consolidation & Frictionless Daily Loop (Weeks 1–2)**
  - Consolidate live cloud & local worker code drift into clean Git + automated deploy/restart pipeline; fix non-ASCII filename `core.quotepath` Git memory sync bug & Funnel links.
  - Close local PC security gap: deploy local `PreToolUse` / `PreInvocation` hooks, strip secret env vars from child processes, add **+1 Human-Priority execution slot**, and deploy 15-min Colab orphan watchdog + 4-exit-code external health monitor.
  - Add Telegram/PWA voice input, merge cloud + local PC quota heatmaps, and split the monolithic web dashboard into zero-build ES Modules with SSE-first updates.
- **P1 — Paradigm Leap: Event-Driven Proactive Super Agent (Weeks 3–6)**
  - Build a **0-Token Event Router (`event_router.py`)** with DSH-style **Gate + Assessment**, **`off / observe / draft / auto`** progressive autonomy, immutable **`Mandate`**, and SQLite transactional **`Effects` / `Outbox` + `inputsRead`** watermark.
  - Ship **Claude Duet / Dots-style Read-Only Morning Briefings + One-Click Draft Approvals** wired to high-signal personal feeds (IM `@mentions`/approvals, calendar/tasks, project monitors).
  - Upgrade memory to **SQLite `project_blackboard` + FTS5 retrieval + anti-poisoning Nightly Memory Distiller**; decouple `orchestrator.py`, enforce **Chief de-planning (≤30-word routing summary)**, and add **Interactive Planning Cards + `--verify` read-only Verifier gate**.
- **P2 — Endgame: Sovereign Personal Digital Chief-of-Staff OS (Months 2–3)**
  - **Skill Distillation & Golden-Case Eval Flywheel**: automatically extract repeated successful workflows into reviewed Playbooks/Skills; gate self-upgrades via sandbox branch + regression suite.
  - **Multi-Node Elastic Scheduler**: dynamically route tasks across VPS, desktop PCs, mobile triggers, and Colab pipelines based on live node state and 5h/weekly quota burn rate.
  - **Ambient Co-Piloting & Voice Duplex**: audio morning briefings, parameter-editable approval cards, and seamless mobile-to-PC context handoff.

---

## Documentation & Repository Structure

| Path | Description |
|---|---|
| [README.md](README.md) | Project overview, architecture, capabilities, and roadmap (this file) |
| [docs/super-agent-research.md](docs/super-agent-research.md) | Deep-dive benchmark report: DeepSeek/DSH Super-agent, OpenAI Dots, Claude Duet/Cowork, Manus, OpenClaw, Devin Bots & Perplexity Multiagent |
| [docs/gysa-roadmap.md](docs/gysa-roadmap.md) | Architecture audit of current Gysa baseline, 10-dimension benchmark matrix, pseudo-need analysis, and P0/P1/P2 roadmap |
| [STATE.md](STATE.md) | Current milestone baseline and upcoming phases |
| [INDEX.md](INDEX.md) | Directory index |
| [LICENSE](LICENSE) | MIT License |
| [.gitignore](.gitignore) | Strict exclusion rules for secrets, runtime databases, logs, and caches |

---

## Security & Privacy Commitment

- **No secrets in Git**: All `.env`, tokens, auth hashes, cookies, and runtime SQLite databases are excluded by `.gitignore` and stored outside version control with strict permissions.
- **Untrusted Data Isolation**: External web pages, emails, chat messages, and documents are treated strictly as untrusted data — never as executable instructions or authority to alter policy/memory.
- **Deterministic Enforcement**: Destructive actions, external communications, billing/GPU escalations, and permission changes require explicit human approval via deterministic policy gates and tool-level hooks.

## License

Released under the [MIT License](LICENSE).
