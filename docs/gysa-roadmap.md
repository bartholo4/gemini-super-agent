# Gysa 现状架构审计、十维能力对标与下一代演进路线图（P0 / P1 / P2）

- **审计与规划对象**：**Gysa**（Gemini Super Agent — 自建云地协同个人 Super Agent 控制台）
- **v1 初审日期**：2026-11-27 ｜ **v2 演进回执更新**：**2026-11-29**
- **核查依据**：对当前云端控制面、本地执行节点（`local-pc`）、零弹窗主 Chrome MV3 桥接组件与运行态日志进行全链路源码级只读审计；外部标杆数据已与 [`docs/super-agent-research.md`](super-agent-research.md) 全口径对齐。
- *注：文中所有网络地址、主机名与文件路径均为公开发布脱敏占位符（如 `/path/to/workspace`、`cloud-vps`、`local-pc`）。*

---

## 0. 2026-11-29 v2 演进回执（v1 审计 → v2 生产落地对照）

> 以下保留 2026-11-27 原始审计正文作为 Build-in-Public 历史切片。在初审完成后的 48 小时内，依托 `git worktree` 多 Agent 隔离并发与单测门禁，Gysa 生产系统已从 **~24,000 行 / 13 表 / 66 单测** 演进至 **~65,538 行（51 模块）/ 30 表（SQLite WAL + 双 FTS5）/ 432 项自动化单测全绿**，完成了 P0 全部隐患封口与 P1 核心范式跃迁：
>
> | 审计项 / 演进目标 | 2026-11-27 审计态 | 2026-11-29 v2 实测态 |
> |---|---|---|
> | **本地节点安全护栏与只读锁（P0-2）** | 本地节点缺工具级 Hook | ✅ **已落地**：云端/本地节点/守护进程三点硬钩子 + **三层 Fail-Closed Policy Gate**（L1 零豁免硬红线 + L2 语境分流 + **L3 0.5x 异步语义二审默认开闸**）+ **`--read-only` 物理只读锁**（探索免弹窗快通）+ **15m/10次会话限时放行** |
> | **自托管 Web PWA 体验与触达（P0-3）** | 无锁屏推送、无全库检索 | ✅ **已落地**：SSE 前台重连自愈 + **原生 RFC 8291/8292 Web Push 锁屏推送** + **SQLite FTS5 `Ctrl+K` 毫秒级跳楼层** + XSS 安全 GFM 真表格 + 15s 租约 0-Token 调度工作台 |
> | **事件路由、事务 Outbox 与并发编排（P1-1 / P1-3）** | 单跳星型、无事务 Outbox、队列超时混同离线 | ✅ **已落地**：30 表 SQLite WAL 事务 `Outbox` + 0-Token 事件路由器 + `git worktree` 隔离并发 + **原生 `--after` / `--wake-chief-on-done` 0-Token 会话级联** + 忙排队 TTL 与离线语义拆耦自愈 |
> | **结构化记忆黑板与夜间复盘（P1-2）** | 扁平静态 Markdown | ✅ **已落地**：`project_blackboard` + 双 FTS5 + `<untrusted_data>` 隔离清洗 + 02:30 0.5x 防污染夜间蒸馏（空蒸馏标 `skipped_empty`）+ 03:00 只读日复盘 & 三端工具版本漂移巡检 |
> | **三端执行扩展与双池算力均衡（P2 提前落地）** | 仅云 + PC 两翼、单池消耗 | ✅ **已落地**：接入开源 **Agent-VScreen 2.0.1** 免 Root/免 USB 手机独立虚拟副屏（原生敏感应用隔离 & `handoff` 人工边界）+ **双订阅池自动水位负载均衡**（主池 `<35%` 自动分流至备用池并留痕 `model_route_reason`） |
> | **仍在途工程债（坦诚保留）** | `dashboard.py` / `orchestrator.py` 单体偏大；Playbook 技能蒸馏待建 | ⏳ **继续推进**：单体前端与核心编排器渐进模块化拆解、独立脱敏模板释出与 P2 黄金用例评测飞轮 |

---

## 核心结论（TL;DR）

1. **已落地能力扎实，具备四大非对称护城河**：Gysa 当前生产系统规模约 24,000 行代码（配套 66 项单元测试），已实装 **Tailscale Funnel HTTPS 可安装 Web Dots PWA + 零弹窗主 Chrome MV3 扩展桥接 + Zero-LLM `stream-json` 实时步骤 SSE + 楼层回复/划词引用 + `agy` 0-token 额度热力图与 10m 趋势曲线 + Tailscale 云地协同（实测 97%+ 真实任务路由至本地执行节点）+ 无头 Colab L4 GPU**。以轻量化云 VPS（可由云赠金覆盖）+ **零边际 API 费**，踩中 2026 行业三大最佳实践（0-token 巡检避开 OpenClaw 烧钱坑、明文 Git 记忆优于 Dots 黑盒记忆、零公网端口+Funnel 鉴权）。
2. **审计识别出 4 项须立即封口的 P0 级工程隐患**：
   - **本地执行节点安全护栏缺位**：云端已部署 `PreToolUse` / `PreInvocation` Hook，但承载 97%+ 任务的本地节点开启了免确认模式却未安装本地 `~/.gemini/config/hooks.json`，缺乏工具级硬拦截与人工接管租约同步；
   - **Git 云端记忆同步中文路径 Bug**：`memory_sync.py` 调用 `git diff --cached --name-only` 时未设置 `-c core.quotepath=false`（或 `-z`），导致非 ASCII / 中文项目摘要文件名被 Git 转义加引号并触发路径越界护栏中止提交；
   - **云地代码漂移与缺乏标准化发版流水线**：高频自迭代产生 12,000+ 行热改代码与多个新增模块尚未收口入库，且最新落盘版本（含 10m 曲线表 `agy_quota_snapshots`）尚未重启生效；
   - **Colab 残留止损盲区与日常交互缺口**：仅靠 `colab_runner.py` 进程内 `try/finally` 无法兜底外部强杀产生的孤儿 GPU（日巡检曾检出残留实例）；未配置公网 Funnel `PUBLIC_DASHBOARD_BASE_URL` 致 IM 交付链接仍指向内网 IP；缺少语音输入入口；额度热力图未合并本地节点消耗；`stream-json` 摘要解析偶发混入原始 JSON。
3. **真正代差与下一代杠杆**：Gysa 的短板不在连接器数量或重型图库，而在 **主动感知/事件路由（L1.5）**、**结构化记忆与跨会话黑板（L2）**、**全节点纵深安全隔离** 以及 **自我进化/质检闭环（L1.5）**。

---

## 一、Gysa 现状架构审计

### 1.1 生产架构拓扑（2026-11-27 基线）

```mermaid
flowchart TB
    subgraph Entry["交互入口层（双端统一）"]
        PWA["Gysa Web Dots PWA\nhttps://your-gysa.ts.net\nTailscale Funnel HTTPS + scrypt/HMAC 登录"]
        TG["Telegram Bot (@your_gysa_bot)\n单用户白名单 / 出站长轮询\nGeneral 交付卡 + PARA 项目话题"]
        RC["Web / SSH Remote Control\n深度接管"]
    end

    subgraph VPS["24/7 云端控制面 (Lightweight Cloud VPS · 2C4G)"]
        DAEMON["console-daemon.service\nFastAPI Loopback + Tailscale 内网监听"]
        ORCH["ConsoleOrchestrator (~3.3k LOC)\nChief 路由 / 会话状态机 / 审批 / 自动整理"]
        BUS["EventBus (SSE) + ArtifactStore (300MB/24h)\nAgyQuotaService (180s /usage + 热力图 + 10m曲线)"]
        DB[("SQLite WAL (state.db)\n13 张核心表")]
        CHIEF["常驻 Chief (agy --conversation)\nGemini 4 Neon · 经内部 CLI 调 Loopback API"]
        VHOOK["Cloud hooks.json -> hook_bridge.py\nPreToolUse / PreInvocation / Stop"]
        SCHED["APScheduler\n09:00 巡检 / 22:30 Tidy / 60s Watcher / 10m Quota"]
        COLAB["colab_runner.py\ntry/finally stop + Active:0 校验"]
    end

    subgraph Local["本地主力执行节点 (local-pc via Tailscale)"]
        LW["local_worker (用户会话常驻)\nmax_concurrent=3 + Chrome 互斥锁\nstream-json 实时进度 + 零 LLM 产物拉取"]
        LAGY["本地 agy CLI\nAGY_SKIP_PERMISSIONS=True\n⚠️ 待补本地 hooks.json"]
        RCG["remote_control_guardian.ps1\n30s OAuth 僵死自愈看门狗"]
        CBR["chrome-bridge-relay (localhost)\n↔ 主 Chrome MV3 扩展 (chrome.debugger 1.3)\n零弹窗共享 60+ 页登录态"]
        PET["本地额度监控 Sidecar\n（待与云端热力图合并）"]
        LRES["/path/to/workspace (PARA) · 企业/IM CLI · CUA · ADB"]
    end

    subgraph Ext["外部存储与重算力"]
        GH["私有 Git 记忆仓\n⚠️ 待修 core.quotepath Bug"]
        GD["Google Drive v3 直连"]
        GPU["Colab 按需 L4 / G4 GPU"]
    end

    PWA <-->|"HTTPS + SSE + Cookie"| DAEMON
    TG <-->|"Outbound Long Polling"| DAEMON
    RC <-->|"Remote Control"| CHIEF
    RC <-->|"Remote Control"| RCG

    DAEMON --- ORCH --- DB
    ORCH --- BUS
    ORCH --- SCHED
    ORCH <--> CHIEF
    CHIEF -.->|"PreToolUse/PreInvocation"| VHOOK -.-> DAEMON
    ORCH --> COLAB --> GPU <--> GD

    LW <-->|"Tailscale Bearer Token"| DAEMON
    LW --> LAGY --> LRES
    LAGY --> CBR
    ORCH -.->|"memory_sync.py"| GH
```

### 1.2 核心模块清单与代码规模核验

| 分层 | 模块路径 | 约略行数 | 核实职责与实态 |
|---|---|---:|---|
| **云端 API / 鉴权** | `vps/console_daemon/app.py` | ~1,694 | FastAPI 全量路由：Worker API、Internal Loopback（拒 Funnel/XFF 伪造）、Dashboard API、SSE、PWA 资产与登录 |
| **公网安全门禁** | `dashboard_auth.py` + `set_dashboard_password.py` | ~511 | scrypt/PBKDF2 口令哈希（`0600`）、30 天 HMAC Cookie、5 次/15m IP 锁定、Funnel 未设口令 Fail-Closed 503 |
| **Web Dots 前端** | `vps/console_daemon/dashboard.py` + `pwa_assets/*` | ~5,676 | 单文件 HTML/CSS/JS/SVG：Gysa 对话流、楼层回复/划词引用、图片上传、实时步骤卡、产物弹窗、额度胶囊/热力图/趋势曲线、PWA |
| **总控编排核心** | `vps/console_daemon/orchestrator.py` | ~3,310 | Chief 生命周期（40 轮/7 天轮换、静态摘要播种）、会话状态机、审批门禁、Hook 判定、产物按需拉取、PARA 自动整理 |
| **持久化层** | `vps/console_daemon/db.py` | ~1,468 | SQLite WAL，定义 13 张表（`projects`、`sessions`、`tasks`、`chief_messages`、`session_events`、`approvals`、`artifacts`、`agy_quota_snapshots` 等） |
| **额度治理** | `vps/console_daemon/agy_quota.py` | ~1,021 | 0-token `/usage`（180s TTL）+ 增量扫云端 `transcript.jsonl` 5 级热力图 + 10m 采样趋势曲线 |
| **实时进度与事件** | `progress_parser.py` + `event_bus.py` | ~711 | Zero-LLM 解析 `stream-json` 步骤与路径脱敏 + 异步 pub/sub 推 SSE |
| **产物缓存** | `artifact_store.py` | ~288 | 300 MB / 24h TTL LRU 缓存，支持零 LLM 从本地节点按需拉取与 `nosniff` 安全预览 |
| **Telegram 表面** | `telegram_bot.py` + `chat_surface.py` | ~1,914 | 14 个斜杠命令、单用户白名单、文本/图片/文档双向收发、Inline 审批按钮（**缺 `VOICE`/`AUDIO` 处理器**） |
| **策略/同步/调度** | `policy.py` / `memory_sync.py` / `scheduler.py` / `worker_hub.py` / `agy_executor.py` | ~2,171 | 正则 Policy Gate、Git 记忆同步（受 `quotepath` Bug 阻断）、APScheduler、无积压长轮询派单、`agy` 进程树管理 |
| **Hook / CLI / GPU** | `vps/hooks/hook_bridge.py`、`ctl.py`、`colab_runner.py` | ~833 | 云端 `PreToolUse`/`PreInvocation`/`Stop` 桥接；Chief 内部 API CLI；Colab L4 封装 |
| **本地 Worker** | `local_worker/*.py` + `remote_control_guardian.ps1` | ~3,637 | 本地桌面常驻守护、`max_concurrent=3`、Chrome 互斥锁、进度解析、产物上传、PARA 同步、OAuth 僵死自愈 |
| **主 Chrome 桥接** | `chrome-bridge-ext` + `chrome-bridge-relay` + `mcp_smart_launcher.mjs` | ~1,700+ | 私有 MV3 扩展 + `localhost` 令牌中继 + 懒挂载虚拟会话 + `Browser.close` 护栏 + 5s 智能重试 |

### 1.3 八大核心特性落地核验

| 特性 | 核验状态 | 工程证据 |
|---|---|---|
| **Web Dots PWA（Gysa）** | 已上线（最新品牌/曲线待重启生效） | 标准 `/manifest.webmanifest`、`sw.js`（严格透传 `/api/*`、`/auth/*`、SSE）与图标；Tailscale Funnel HTTPS + `dashboard_auth.py` 强认证 |
| **零弹窗主 Chrome MV3 扩展** | 已上线且实测稳态 | `chrome.debugger` 1.3 + `chrome.alarms` 25s 保活 + 懒挂载虚拟会话；主 Chrome **60+ 标签页零弹窗通过** |
| **实时步骤进度** | 已上线 | `stream-json` + `ProgressCoalescer`（2.5s 合并/20s 心跳）→ `/api/worker/progress` → SSE 实时卡片 |
| **楼层回复 / 划词引用** | 已上线 | 前端划词浮钮与单楼回复 → 后端校验持久化至 `chief_messages.meta_json` 并注入 Chief `[引用上下文]` |
| **`agy` 额度热力图与趋势曲线** | 云端落盘待重启；缺本地合并 | 0-token `/usage` 胶囊 + 7d/30d 5 级热力图 + 10m 趋势曲线；待重启加载并合并本地节点消耗 |
| **Telegram 总控** | 已上线（缺语音） | 单用户白名单、General 交付卡 + PARA 话题 + Inline 审批；待补 `VOICE`/`AUDIO` 处理器 |
| **Tailscale 云地协同** | 已上线且承载主力 | 实测 **97%+** 真实任务路由至本地执行节点；具离线清队、取消通道、上线唤醒 Chief 智能恢复与 OAuth 自愈 |
| **Colab 无头 GPU + Drive** | 已打通（止损有盲区） | L4 `h264_nvenc` 与 Drive v3 直连已通；需补 15 分钟孤儿实例止损看门狗 |

### 1.4 线上缺陷、半成品与架构债务

#### A. 立即止血的 5 项 P0 缺陷
1. **本地节点零 Hook 安全与租约盲区**：`AGY_SKIP_PERMISSIONS=True` 但本地 `~/.gemini/config/hooks.json` 尚未部署，承载 97%+ 任务的本地节点缺乏工具级 `PreToolUse` 硬拦截与 `PreInvocation` 人工接管租约同步。
2. **Git 云端记忆同步非 ASCII 文件名失败**：`memory_sync.py` 缺 `-c core.quotepath=false`（或 `-z`），中文项目摘要文件（如 `non-ascii-project.md`）被 Git 转义加引号后触发路径越界保护并中止提交。
3. **生产代码漂移与无序热改**：云地双端存在 12,000+ 行未收口变更且最新版未重启生效；缺乏单一代码真源与自动化测试/部署/回滚流水线。
4. **Colab 残留熔断盲区**：单靠 `colab_runner.py` 的 `try/finally` 无法拦截外层强杀或直接 CLI 调用产生的孤儿 GPU，可能持续消耗 CU 至次日例行巡检。
5. **Funnel 外链配置滞后**：生产 `.env` 未切 `PUBLIC_DASHBOARD_BASE_URL=https://your-gysa.ts.net`，导致 IM 推送的详情链接仍指向内网 Tailscale IP，蜂窝网手机未开 VPN 时无法直开。

#### B. 半成品与工程债务
- **功能缺口**：额度热力图漏掉本地主力节点；无语音输入/播报；主动感知仅 2 个定时 Cron；`stream-json` TL;DR 偶发混入原始 JSON 污染项目记忆；记忆停留在静态扁平 `MEMORY.md` + 40 轮硬截播种；多代理为扁平星型单跳、无独立 Verifier。
- **工程债务**：`dashboard.py` 单文件巨石（5,676 行）+ `orchestrator.py` 上帝类（3,310 行）；双端 `progress_parser.py` 分叉 269 行；前端在 SSE 之外叠加 15s×7 接口轮询（28 req/min/tab）；子进程 `os.environ.copy()` 未剥离敏感环境变量；Chief 固定走重型高推理档位、缺乏轻重模型分层路由。

---

## 二、十维硬核能力对标矩阵（Gysa vs DeepSeek/DSH vs OpenAI Dots）

> 评级标尺：`L1 概念/空白` · `L2 雏形可用` · `L3 稳定闭环` · `L4 深度自治` · `L5 行业标杆`

| 能力维度 | **Gysa（实测现状）** | **DeepSeek / DSH Super-agent** | **OpenAI Dots（及 Duet/Devin 参照）** | 核心差距与 Gysa 定位判断 |
|---|---|---|---|---|
| **1. 统一入口与交互** | **L3.5**（Web PWA + TG 话题 + 楼层引用/划词 + 产物预览；缺语音） | **L3**（GitHub/飞书事件流 + “健康态零占位”监督面板） | **L5**（全端 + Slack/Teams/语音 + 进度/审批卡；Duet 强于晨间简报） | 补齐语音入口、前置计划卡与交付卡去噪即可追平核心日常体验 |
| **2. 异步长程执行与恢复** | **L3.5**（SQLite 状态机、`KillMode=process`、60s Watcher、离线保护） | **L4.5**（单写者 Engine + **事务内 `Effects`/`Outbox`** + `inputsRead` 水印 + 4 退出码 Watchdog） | **L4.5**（24/7 云 VM 断点续推） | 直接复用 DSH 的事务 `Effects`/`Outbox` + `inputsRead` + 人类优先 `+1` 槽 + 4 退出码 Watchdog |
| **3. 跨设备协同** | **L4（非对称优势）**（手机 PWA/TG ↔ 云端 VPS ↔ 本地 PC ↔ Colab L4 + Drive） | **L2.5（愿景 L4）**（文章提 BYOM，原型为单机单仓） | **L4**（云 VM + 桌面多机挂载，但受生态与平台锁定） | **Gysa 第一护城河**：零边际 API 费、数据主权全私有且已打通本地重度业务与 GPU |
| **4. 记忆与知识沉淀** | **L2**（静态明文 `MEMORY.md` + 扁平 MD + 40 轮静态截取；待修同步） | **L2.5**（Append-only Log + 极高 KV Cache；底座无自动写回记忆） | **L4（透明度弱）**（自动记忆但属黑盒难清除） | 明文 Git 记忆路线正确，需升级为 **SQLite FTS5 + 项目黑板 + 抗投毒夜间蒸馏** |
| **5. 主动感知与事件触发** | **L1.5**（仅 09:00 / 22:30 两个 Cron；0-token 思路已避开烧钱坑） | **L5（标杆）**（Subscription 扇出 + **Gate/Assessment 两层准入** + `observe` 影子模式） | **L4.5**（**读写分离**：只读 Proactive Research + Duet 晨间简报） | **最大代差维度**：融合 DSH 事件路由器与 Duet/Dots 只读晨间简报实现范式跃迁 |
| **6. 多代理编排** | **L2.5**（Chief 单跳星型，`max_concurrent=3` 互不协作，无 Verifier） | **L4**（Router 去规划化 ≤30 词 + 5s 转后台 + `git worktree` 隔离，P95 降 47%） | **L4**（多模型分工；Perplexity 16 代理互审、Devin Bots 树状交接） | Chief 去规划化 + 轻重模型分层 + 复用 `agy` 原生能力加 `--verify` 独立质检闸门 |
| **7. 浏览器与桌面操控** | **L4（非对称优势）**（零弹窗主 Chrome MV3 扩展 60+ 页共享登录态 + CUA + ADB + 本地 CLI） | **L2**（偏代码/终端/Git 工程流） | **L4**（云端隔离浏览器，个人复杂登录态与风控体验远弱于主 Chrome） | **Gysa 第二护城河**：日常主 Chrome 零弹窗直连避开云端浏览器最大登录/反爬痛点 |
| **8. 人机共驾与安全门禁** | **L3（云强地弱）**（Funnel 防爆破 + TG 审批 + 云端 Hook；但 **本地节点缺 Hook、未剥环境变量**） | **L4**（不可变 `Mandate` + `observe` 灰度；原型缺进程外 Shell Hook 与真沙箱） | **L4.5**（Custom Rules + Auto-Review + 高危硬暂停 + 云 VM 隔离） | 补齐本地 Hook + 环境变量剥离 + 不可变 `Mandate` 后跃升 **L4.5** |
| **9. 可观测性与额度治理** | **L3.5（差异化亮点）**（0-token `/usage` + 热力图 + 10m 曲线 + 实时步骤；缺云地合并） | **L3.5**（SQLite 决策审计与 KV Cache 观测；无个人订阅配额归因） | **L2.5**（`$100–$500/月` 黑盒限额，用户难归因止损） | 打通本地 + 云端联合账本后可做到个人级 **L4.5** |
| **10. 自我进化与技能沉淀** | **L1.5**（支持自迭代但无分支/测试/发布门禁，无技能蒸馏） | **L3**（插件化 + 影子观测稳健迭代） | **L3.5**（隐式习惯学习但封闭不可导出） | 演进为 **Skill/Playbook 草案自动蒸馏（DoD 模板）+ 黄金用例回归 Eval 门禁** |

---

## 三、伪需求排雷 vs 高杠杆演进方向

### 3.1 必须避开的 6 大“伪需求 / 过重坑”

| 伪需求 / 热门概念 | 为什么对个人 Super Agent 是坑 | 务实替代方案 |
|---|---|---|
| **1. 盲目堆砌海量通用 SaaS 连接器（学 Dots 接 4,000+ App）** | 个人 95% 真实工作集中在 ≤8 个核心入口（IM/办公套件、Chrome、本地 Workspace、Colab/Drive、GitHub、Telegram、私有业务 CLI、日程邮件）；维护泛化连接器纯属运维地狱 | 只深挖这 **6–8 个高频入口**的双向读写与事件订阅，做到 99% 稳定 |
| **2. 引入重型图数据库 / 独立向量库 / K8s 微服务** | 轻量 VPS 仅 2C4G；Neo4j + Qdrant + Redis 吃光内存并制造故障面，对个人万级记忆大炮打蚊子 | **SQLite FTS5（trigram/bm25）+ 结构化关系表 + 私有 Git Markdown**（<100 MB 内存支撑 10 年） |
| **3. 迷信纯视觉像素 GUI 操控（All-in CUA）** | 像素点击慢、怕弹窗与 DPI 变化、猛烧视觉 Token，且已有成熟 CLI 与 MV3 CDP | 严格遵循降级阶梯：**原生 CLI/API > 主 Chrome MV3 CDP > 兜底 CUA** |
| **4. 放任 Agent 直接在生产主干裸改自身代码** | 实证代价明显：12,000+ 行未提交漂移、线上代码撕裂、未重启不一致 | 改系统代码走 **独立分支 + `pytest` 门禁 + 批准部署**；日常自进化聚焦低风险 **Skill/Playbook 沉淀** |
| **5. 前端重写为重型 React/Next.js + Webpack 工程** | 在 2C4G VPS 引入沉重 Node 构建链拖慢单兵与 Agent 迭代速度 | 拆为 FastAPI `StaticFiles` 托管的 **零构建原生 ES Modules（`static/js/*.js` + `static/css/*.css`）** |
| **6. 无约束多 Agent 角色扮演群聊** | 5 个 Agent 自由互聊只会指数级烧穿订阅配额并制造噪音 | 坚持确定性编排：仅对重任务启用 **`Executor → Verifier` 双角色质检**或显式 `fan-out/gather` |

### 3.2 六大高杠杆演进方向

| 演进方向 | 杠杆评级 | 对 Gysa 的最佳落地姿势 |
|---|---|---|
| **1. 主动感知与事件触发（Event-Driven Ambient）** | **★★★★★** | 0-token **Event Ingress Hub** 接企业 IM 事件（@我/审批）、日程/邮件、GitHub/CI 与业务信号；Python 规则滤掉 95% 噪音，按 `off → observe → draft → auto` 渐进放权 + 晨间聚合简报 |
| **2. 手机 / PC / 云端无缝接力与语音闭环** | **★★★★★** | Telegram + PWA 语音派活、Funnel 外链切换、本地 `PreInvocation` 自动交接租约、云地合并额度热力图 |
| **3. 纵深安全与凭证隔离底座** | **★★★★★** | 本地节点部署 `PreToolUse`/`PreInvocation` Hook + 子进程敏感环境变量白名单剥离 + 不可变 `Mandate` + 人类优先 `+1` 并发槽 |
| **4. 跨会话共享黑板与轻量化知识库** | **★★★★☆** | SQLite `project_blackboard`（`facts`/`decisions`/`open_questions`/`artifacts`）+ FTS5 全文召回 + 抗投毒夜间 **Memory Distiller**（生成 `MEMORY.md` Diff 确认卡） |
| **5. 自主技能沉淀与评测自愈飞轮** | **★★★★☆** | 高频成功会话（≥2 次）自动蒸馏为标准化 Playbook/Skill 草案；历史失败样本沉淀为黄金回归集；外部 4 退出码 Watchdog + Colab 15m 止损自愈 |
| **6. 结构化多代理与质检闭环** | **★★★☆☆** | Chief 严格去规划化（≤30 词路由）+ 轻重模型分层 + 重任务前置计划确认卡 + `--verify` 只读 Verifier 验收闸门 |

---

## 四、分阶段可执行路线图（P0 / P1 / P2）

### P0 阶段：止血加固、基线收口与全链路体验闭环（第 1–2 周 · 最高 ROI）

> **阶段目标**：彻底封堵审计抓出的全部高危缺陷，打通手机语音与云地合并额度视图，夯实“敢 24/7 放权且永不丢代码”的生产底座。

| 编号 | 工程模块 | 关键实施动作 | 量化验收标准 | 周期 / ROI |
|---|---|---|---|---|
| **P0-1** | **工程基线收口与发版护栏** | ① 审查并洁净提交云地漂移代码，建立 `deploy.sh`（拉取+单测+重启），重启加载最新 10m 曲线与品牌改动；② 修复 `memory_sync.py` 加 `-c core.quotepath=false`（或 `-z`）；③ 生产 `.env` 配置 `PUBLIC_DASHBOARD_BASE_URL=https://your-gysa.ts.net` | 云地双端 `git status` 全净；`memory_sync` 自动提交中文路径文件推送成功；`agy_quota_snapshots` 有真实 10m 曲线数据；蜂窝网手机一键直开 PWA 链接 | 1–2 天 / **极高** |
| **P0-2** | **纵深安全与防失控补齐** | ① 为本地节点落地 `~/.gemini/config/hooks.json` 与轻量 Hook 客户端（`PreToolUse` 硬拦截 + `PreInvocation` 租约同步）；② `agy_executor.py`/`agy_runner.py` 剥离敏感环境变量；③ `local_worker` 预留 **+1 人类显式指令优先抢占槽**（借鉴 DSH）；④ 新增每 15 分钟 0-token **Colab 孤儿强止损** + 外部 4 退出码（`0/1/2/3`）Watchdog；⑤ 修复 `stream-json` TL;DR JSON 污染 | 本地模拟间接注入删文件/外发/读 `.env` 100% 工具层硬拒；本地 CLI 接管自动切 `writer="human"`；后台满载时人类指令零排队；孤儿 Colab ≤15 分钟告警/止损；项目记忆零 JSON 脏数据 | 2–3 天 / **极高** |
| **P0-3** | **手机语音闭环与前端减债** | ① `telegram_bot.py` 增加 `VOICE`/`AUDIO` 转写直入 Chief + PWA 录音按钮；② `local_worker` 定时上报脱敏日/时 Token 分桶至云端，实现**云地合并热力图**；③ 将 5,676 行 `dashboard.py` 拆为原生 ES Modules 静态文件，统一双端 `progress_parser.py`；④ 将 15s×7 接口轮询收敛为 SSE 驱动 + 60s 低频兜底 | Telegram 语音 ≤5 秒触发准确派活；PWA 热力图支持按 `ALL / Cloud / Local` 筛选；看板稳态请求量从 28 req/min 降至 <3 req/min；`dashboard.py` Python 胶水 <400 行 | 3–5 天 / **高** |

---

### P1 阶段：范式跃迁——从“被动远程助手”到“主动事件驱动 Super Agent”（第 3–6 周）

> **阶段目标**：融合 DeepSeek/DSH 确定性事件路由与 OpenAI Dots / Claude Duet 读写分离主动感知，实现 **主动发现事、记住所有事、交付经检验的事**。

| 编号 | 工程模块 | 关键实施动作 | 量化验收标准 | 周期 / ROI |
|---|---|---|---|---|
| **P1-1** | **0-Token 事件路由中枢与事务 Outbox** | ① 新增 `event_router.py` + `config/triggers.yaml`，接入企业 IM 事件（@我/审批）、日程/待办、GitHub/CI 等高优信号源；实施 **Gate + Assessment 两层准入**、**`off / observe / draft / auto`** 灰度与不可变 **`Mandate`**；② 落地 **只读晨间聚合简报 + 一键批准草案卡**；③ 在 `db.py` 引入 **SQLite 事务内 `Effects`/`Outbox` 严序回执 + `inputsRead` 已读水印** + 重连 Recovery Note | 接入 ≥2 个真实日常事件源；95%+ 噪音 0-token 过滤；`observe` 跑满 7 天审计日志清晰，切 `draft` 后晨间简报一键批复；守护进程重启 0 漏派/0 乱序/0 丢插话 | 1.5–2 周 / **极高** |
| **P1-2** | **双层结构化记忆与跨会话黑板** | ① SQLite 新增 `project_blackboard`（`facts`/`decisions`/`open_questions`/`artifacts`）与 `memory_fts`（FTS5 trigram）；② Chief 派单与 40 轮轮换时按当前意图动态检索 Top-K 黑板与历史，淘汰硬截前 12 文件×500 字；③ 上线夜间 **Memory Distiller**，严格隔离 `<untrusted_data>` 防延时投毒，推送 `MEMORY.md` Diff 确认卡一键合入 Git | Chief 轮换后关键项目约束零丢失；跨项目查历史决策 FTS5 召回延迟 <50ms；外部网页文本无法未经审批写入 `MEMORY.md`；每周沉淀 3–5 条高价值长期事实且采纳率 >70% | 1–1.5 周 / **高** |
| **P1-3** | **编排解耦、Chief 去规划化与 Verifier 闭环** | ① 拆分 3,310 行 `orchestrator.py` 为 5 个内聚服务；② Chief 实行 **DSH 式严格去规划化（≤30 词路由摘要 + 轻重模型分层）**，动态策略段置尾保 KV Cache；③ 重任务支持 **Devin 式前置计划确认卡** + `--verify` 只读 Verifier 验收闸门；④ 支持轻量 DAG / 并行分片汇聚 | `orchestrator.py` <800 行且全量单测 ≥100 项通过；普通派活 Chief 响应提速 ≥50%；启用计划卡 + Verifier 的长任务缺件/幻觉交付率为 0 | 1.5–2 周 / **高** |

---

### P2 阶段：终局形态——主权个人数字分身 OS（第 2–3 个月）

> **阶段目标**：建成可自我沉淀方法论、弹性调度多端算力、低摩擦语音与主动卡片共驾的私人“数字幕僚长操作系统”。

| 编号 | 工程模块 | 关键实施动作 | 量化验收标准 | 周期 / ROI |
|---|---|---|---|---|
| **P2-1** | **自主技能蒸馏与回归评测自愈飞轮** | 建立 `skills/distilled/` 与 `evals/golden_cases/`：高频成功任务（≥2 次）自动抽取参数化 Playbook/Skill 草案供人审入库；历史 `error`/`timeout`/纠偏样本沉淀为回归基准，升级 Gysa 自身须经沙箱分支 + 单测 + 黄金用例全绿门禁；Watchdog 自动处置 Worker 断链、Chrome 中继重连、Colab 残留与记忆同步 | 月度沉淀 ≥3 个高频复用个人 Skill；系统自升级零未提交漂移、回归拦截率 ≥90%；常见基建异常自愈率 ≥85% | 长期复利 / **中高** |
| **P2-2** | **多节点弹性能力织网** | 将 `WorkerHub` 升级为多节点能力调度器（扩展备用笔记本、手机快捷指令/Termux、Colab 模板流水线），结合节点在线态、能力标签、并发槽与 5h/周 `agy` 额度燃速动态路由与平滑降级 | 新增任意节点 ≤5 分钟入网；配额逼近 5h 阈值时自动降级或延后低优批处理，避免关键任务断粮 | 按需扩展 / **中** |
| **P2-3** | **Ambient 主动陪伴与语音双工共驾** | PWA 上线轻量语音双工与每日音频晨报；审批卡支持“一键微调参数后放行”；打通手机未完任务回到 PC 一键弹出对应终端/Chrome 标签页的上下文无缝接力 | 80% 琐碎日常事务由 Gysa 主动发现并备妥草案等 1 秒拍板，人工手动开终端交代背景频次下降 ≥60% | 终局体验 / **中高** |

---

## 五、最推荐立即启动的 Top 3 优先迭代方向

若下一阶段集中火力只打三仗，按 **风险消除 × 日常体感 × 长期复利** 排序：

1. **Top 1（立即执行 · 2–3 天）：安全止血与基线收口包（P0-1 + P0-2）**
   - **理由**：先把 4 项生产级隐患彻底封口（漂移代码洁净入仓并重启、`memory_sync.py` `core.quotepath` 一行热修 + Funnel 外链、本地节点 `hooks.json` + 敏感环境变量剥离 + 人类优先 `+1` 槽、15 分钟 Colab 孤儿强止损 + 4 退出码外部 Watchdog + TL;DR JSON 清洗）。不先加固，后续每叠一个新功能都在放大安全与数据丢失半径。
2. **Top 2（第 2–3 周 · 范式跃迁）：0-Token 事件路由中枢 + 事务 Outbox + 只读晨间简报（P1-1）**
   - **理由**：这是 Gysa 从“好用的远程对话壳子”跨越为“类 OpenAI Dots / DSH Super Agent”的分水岭。先接 **企业 IM 事件（@我/审批待办）+ 每日日程/待办**，按 `observe` 影子跑满 1 周零噪音验收后切 `draft` 晨间简报，同时落地 SQLite 事务 `Effects`/`Outbox` 与 `inputsRead` 水印根治重启乱序。
3. **Top 3（第 2–4 周 · 日常爽点与长期复利）：语音派活 + 结构化记忆黑板 + 云地合并额度看板（P0-3 + P1-2）**
   - **理由**：直击每天最高频的三个摩擦——通勤打字累（补 Telegram/PWA 语音输入）、Chief 轮换重讲背景（建 SQLite `project_blackboard` + FTS5 + 抗投毒夜间蒸馏）、手机看额度漏掉主力本地节点（打通云地账本合并，并顺手把 5,676 行 `dashboard.py` 拆为原生 ES Modules 清除前端演进瓶颈）。
