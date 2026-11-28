# Gemini Super Agent (`Gysa`) Project State

- **Last Updated**: 2026-11-28
- **Current Phase**: Public Architecture Showcase & Pre-Release Polish (4K Diagram + README Refresh + OPSEC Verified)

## Current Baseline

1. **Repository & Public Showcase Ready**: Public repository scaffolded under MIT License with `README.md`, `STATE.md`, `INDEX.md`, `LICENSE`, `.gitignore`, 4K sanitized visual architecture diagram (`docs/assets/architecture.png`), `docs/super-agent-research.md`, and `docs/gysa-roadmap.md`.
2. **Frontier Super Agent Benchmark Completed** (`docs/super-agent-research.md`):
   - **DeepSeek / DSH Super-agent**: Verified primary source architecture of `deepseek-ai/deepseek-harness` (Cordis composable runtime) and `deepseek-ai/dsh-superagent-prototype` (single-writer Engine, transactional `Effects`/`Outbox`, dual-path admission, `observe` shadow mode, immutable `Mandate`, +1 human-priority slot, 5-second background shell demotion), debunking 3 widespread community misconceptions.
   - **OpenAI Dots & Unified-Entry Frontier**: Benchmarked OpenAI Dots, Claude Duet/Cowork/Dispatch/Code, Manus, OpenClaw (including `CVE-2026-25253`, ClawHavoc, and Heartbeat token-burn lessons), Cognition Devin Bots, and Perplexity Computer Multiagent.
3. **Production Architecture Audit & Roadmap Completed** (`docs/gysa-roadmap.md`):
   - Documented current shipped capabilities (Web Dots PWA, zero-popup Main Chrome MV3 CDP bridge, Zero-LLM `stream-json` live step SSE, floor reply/text-selection quote, 0-token `agy` quota heatmap & 10m trend curves, Tailscale cloud-local delegation, headless Colab L4 GPU).
   - Identified 4 immediate P0 hardening items (local PC hook parity, `core.quotepath=false` fix for non-ASCII Git memory sync, unified deploy/release pipeline, and 15-minute Colab orphan watchdog) alongside P1/P2 paradigm leaps.

## Next Milestones

1. **P0 (Weeks 1–2 — Hardening & Baseline Consolidation)**:
   - Consolidate cloud & local worker code with automated deploy/test/restart pipeline; fix `core.quotepath=false` for non-ASCII memory sync & Funnel link configuration.
   - Deploy local PC `PreToolUse`/`PreInvocation` hooks, child-process secret env stripping, +1 human-priority execution slot, 15-min Colab orphan watchdog, and 4-exit-code external health monitor.
   - Ship voice input (Telegram/PWA), merged cloud+local quota heatmap, and zero-build ES Modules split for the web dashboard.
2. **P1 (Weeks 3–6 — Event-Driven Proactive Super Agent)**:
   - Build 0-Token Event Router (`Gate + Assessment`, `off / observe / draft / auto`, immutable `Mandate`) + SQLite transactional `Effects`/`Outbox` & `inputsRead` watermark.
   - Ship Read-Only Morning Briefings + One-Click Draft Approvals, SQLite `project_blackboard` + FTS5 + anti-poisoning Nightly Memory Distiller, Chief de-planning (≤30-word routing summary), Interactive Planning cards, and `--verify` read-only Verifier gate.
3. **P2 (Months 2–3 — Sovereign Personal Digital Chief-of-Staff OS)**:
   - Automated Playbook/Skill distillation + golden-case regression eval flywheel, multi-node elastic scheduling, and voice duplex ambient co-piloting.
