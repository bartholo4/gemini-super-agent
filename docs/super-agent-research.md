# 2026 前沿 Super Agent 深度调研报告：DeepSeek/DSH、OpenAI Dots 与一线生态全景对标

- **项目**：Gemini Super Agent（对外名称：**`Gysa`**）
- **核验基准日期**：2026-11-27
- **调研方法**：多路并行一手核验（GitHub 官方仓库源码与文档直读 + 2025–2026 公开产品文档、论文与权威安全公告交叉比对）
- **证据分级口径**：全文严格区分三类信息来源，杜绝将社区转述或路线愿景混同为已落地事实：
  - **`[一手官方/源码]`**：直接读取 GitHub 官方仓库源码、官方博客/产品文档/帮助中心、已发布开源运行时，或权威机构公告（NIST NVD、新加坡 CSA）。
  - **`[公开报道/社区]`**：主流科技媒体（Fortune、The Guardian、CNA、TechNode Global）、官方技术长文多源复盘、安全厂商分析及真实用户深度实测。
  - **`[已证伪误传]`**：社区广泛流传但经一手源码反证的说法。

---

## 执行摘要（Executive Summary）

2026 年秋冬季是个人与知识工作 AI 从 **「任务型异步沙箱」** 跨越至 **「24/7 常驻主动型 Super Agent（Always-on Proactive Agent）」** 的分水岭。短短两个月内，三大一线阵营接连落子：
- **OpenAI Dots**（2026-09-29 DevDay，GPT-6 Astra / 6.1 Terra）：云端独立 VM + 桌面端多机本地桥接 + Slack/Teams/语音全渠道 + 只读 Proactive Research；
- **Anthropic Claude Duet**（2026-10-21 预览，Opus 5.5）：移动端「AI 先找你」晨间高信噪比简报 + 预拟草稿一键放行，与云端化 Cowork/Dispatch 及本地 Remote Control Claude Code 形成组合拳；
- **DeepSeek Harness Team (`DSH`) Super-agent**（2026-10-31 开源原型 `dsh-superagent-prototype` + 长文《Super-agent 设计探索》）：以「消耗最少人类注意力、交付最大有效价值」为北极星，给出了目前开源界最硬核的**状态一致性引擎（单写者 Engine + 事务内 `Effects`/`Outbox` + 双路径准入 + `observe` 影子模式 + 不可变 `Mandate`）**；
- 同期 **Cognition Devin Bots**（2026-11-17）发布持久化“AI 工程经理”并支持 bot-to-bot 交接，**Perplexity Computer**（2026-11）上线最多 16 异构前沿模型点对点互审的 **Multiagent**，而极客社区现象级开源网关 **OpenClaw** 则用 **CVE-2026-25253**、**ClawHavoc** 千余恶意技能投毒与 **Heartbeat Token Burn** 给全行业敲响了安全与成本警钟。

对 **Gysa** 而言，核心战略启示极清晰：**切忌照搬大厂重型连接器或黑盒云记忆，应坚守已跑通的“零边际 API 费 + 主权云地协同 + 零弹窗主 Chrome + 0-token 巡检 + 明文 Git 记忆”五大反脆弱优势，同时精准吸收 DSH 的确定性事件/事务状态机与 Dots/Duet/Devin 的读写分离晨间简报与前置计划确认机制。**

---

# 第一部分：DeepSeek / DSH 团队 Super Agent 深度拆解

## 1.1 身份核实与官方发布时间线

**DSH = DeepSeek Harness Team**，系 DeepSeek 旗下负责开源 Agent 运行时框架与主动式 Super-agent 探索的核心工程团队。经实时核验 GitHub 官方仓库与发布记录（截至 2026-11-27），官方产物全景如下 `[一手官方/源码]`：

| 产物 | 官方来源 | 协议 | 发布节点 | 规模与状态 | 定位 |
|---|---|---|---|---|---|
| **DeepSeek Harness (`dsh`)** | [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | MIT | 2026-08-13 | **287.7k Stars**；最新 `dsh-v0.2.3-alpha.2`（2026-11-22） | 底层插件化 Agent 运行时底座（"Everything is a Plugin"） |
| **Cordis 元框架与论文** | [arxiv.org/abs/2608.25512](https://arxiv.org/abs/2608.25512) / [cordiverse/cordis](https://github.com/cordiverse/cordis) | MIT | 2026-08 | *A Programming Paradigm for Spatiotemporal Composability* | DSH 底层时空可组合插件内核 |
| **DSH Super-agent 研究原型** | [deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype) | MIT | 2026-10-31 | **24.7k Stars**；216 文件，v0.1.0 | 面向单 GitHub 仓库 + 可选飞书的主动式编码 Agent Bundle（研究原型） |
| **设计探索长文** | DeepSeek Harness 公众号《Super-agent 设计探索：迈向更自主的 Agent 系统》 | 官方文章 | 2026-10-31 | 随原型同步发表；原型 README 声明文章含内部版与远期方向 | 阐述架构哲学、内部 P95 评测数据与远期演进方向 |

### 源码证伪 3 项社区广泛误传 `[一手官方/源码]`

`dsh-superagent-prototype/README.md` 明确声明开源版本系团队内部版的公开适配研究原型（大部分由 coding agents 编写），与文章中部分内部/远期设计并不等同。对照一手源码，澄清以下常见误读：

| 议题 | 社区常见说法 | 一手核实真相 | 源码/文档证据 |
|---|---|---|---|
| **Router 是否有 Bash 工具** | 多篇解读声称“Router 不配备 Bash 工具，仅做文本调度” | **`[已证伪误传]`** Router 预设（`dsh-superagent-router`）明确挂载了 `bash-sandbox`/`pwsh-sandbox`、`tool-bash`/`tool-pwsh`、`tool-jobs` 与只读 `tool-fs`（`write: false, edit: false`），但强制 5 秒前台转后台 + `noWait` 硬拒绝 `sleep`；“不看代码、不写方案”靠提示词与写入禁用约束 | `cordis.patch.yml:139-173`、`docs/007-architecture.md:507-515` |
| **BYOM 含义** | 部分转述解读为 *Bring Your Own Model* | 文章「计算、状态与环境分离」章节的 BYOM 实指 **Bring Your Own Machine**（脑手分离：云端跑无状态 Loop 与持久状态，端侧仅留轻量无状态 Daemon 调度本机）；DSH 底座虽模型无关，但此处语境为设备接入 | `[公开报道/社区]` 对原文“脑手分离”段交叉复盘 |
| **内置 LLM Watchdog 与云端存算分离** | 社区常将其描述为带独立 LLM Watchdog 的云端分布式多机架构 | **`[开源原型未实现]`** 开源原型无内置 LLM Watchdog，而是靠 **内置 `Effects` 退避重试 + 另一独立 DSH Profile 每小时跑外部脚本按 4 种退出码（`0/1/2/3`）处置**；且原型实为**单机单专属 Profile（tmux 守护）+ 单本地 `orchestrator.sqlite` + 本地 `git worktree`** | `docs/006-deployment.md:5-11, 113-142`、`src/app/store.ts:1-55` |

---

## 1.2 系统构建架构：双级插件体系与确定性状态外壳

DeepSeek Super-agent 由 **底层运行时底座（DSH / Cordis）** 与 **上层领域编排 Bundle（`dsh-superagent`）** 构成。

### 底层底座（DSH / Cordis）四大核心特性 `[一手官方/源码]`
1. **无特权内核（「一切皆插件」）**：模型适配（`dsh-llm`）、工具注册（`dsh-tools`）、会话日志（`dsh-session`）、提示词拼装（`dsh-system-prompt`，34 个 `SECTION_ORDERS` 数值位）乃至主循环（`dsh-agent-loop`，`ReactLoopAgent` + `maxParallelToolCalls=10`）全部作为平等插件挂载在 Cordis 共享上下文 `ctx` 上，支持热加载与**可逆副作用回滚**（卸载即自动回收全部注册与钩子，无需重启进程）。
2. **四层配置叠加**：空表 → Profile 有序 Bundle → `cordis.patch.yml` → home patch → `--patch` overlay；Agent Preset（如 `standard`、`dsh-superagent-router`、`dsh-superagent-worker`）本身也是一组子插件列表，按 Session 隔离挂载。
3. **三事件域接缝**：持久会话事件（`turn/*`、`step/*`、`tool/*`）、活跃 Agent 事件（`agent/pre-step`、`agent/turn-stopping`）、能力瀑布流（`tools/pre-execute` → `tools/execute` → `tools/post-execute`、`approval/request`、`system-prompt/assemble`）。
4. **KV Cache 优先工程纪律**：采用 Append-only 事件溯源日志；将易变的运行态快照（工作目录、审批策略、时间）拆入独立 `user` 消息而非篡改静态 `system` 首节点；支持 `systemPromptUpdate: 'in-history'` 将变更后的系统提示追加到已缓存历史之后，最大化长程对话前缀缓存命中率（公开评测常达 95%–99.6%）。

### 上层编排（`dsh-superagent-prototype`）架构拓扑 `[一手官方/源码]`

```mermaid
flowchart TB
  subgraph External["外部事件源 (Sources)"]
    GH["GitHub Source\n(Notifications / Issues / PR / CI)"]
    FS["Feishu Source\n(Live Events / Topic Poll / History)"]
  end

  subgraph Core["dsh-superagent Bundle (单专属 DSH Profile)"]
    RT["Runtime 组合根 + Passes (每 2s 推进)"]
    ENG["Engine 同步单写者 (engine.ts)\n5 角色 Pick 最小权限视图"]
    POL["Policy 版本化策略层\n白名单 / 3格 Admission / Mandate 复核"]
    SQL[("node:sqlite 单文件 (orchestrator.sqlite)\n9 张表 + JSON 生成列部分索引")]
    EFF["Effects 持久副作用队列\nassessment | launch | delivery | relay | notice | reply"]
    OUT["Outbox 严序回执箱"]
  end

  subgraph Sessions["DSH Managed Sessions (双层隔离)"]
    RTR["Main Session (dsh-superagent-router)\n仅路由/研判，5s 转后台 + noWait 守卫"]
    W1["Worker 1 (worker-<ticketId>)\n独立 Session + git worktree + 5s 转后台"]
    W2["Worker N (worker-<ticketId>)\n可再 spawn Subagent"]
  end

  Panel["Superagent Web Panel (127.0.0.1)\n健康态零占位 · 三问监督视图"]

  GH & FS -->|"SourceContext.receive(Trigger)"| ENG
  ENG <--> POL
  ENG -->|"单事务写入 + afterCommit 入队"| SQL
  ENG -->|"enqueue"| EFF --> SQL
  EFF -->|"assessment / relay / notice"| RTR
  RTR -->|"14 个编排工具"| ENG
  EFF -->|"launch / delivery (WorkerSlots + 人类优先+1槽)"| W1 & W2
  W1 & W2 -->|"6 个执行器工具"| ENG
  ENG -->|"Outbox.send()"| OUT -->|"reply effect (保序退避)"| GH & FS
  Panel <-->|"/orchestrator/api"| ENG
```

### 六大硬核架构原语 `[一手官方/源码]`
1. **同步单写者 Engine + 事务内 `Effects` / `Outbox`**：`src/core/` 零外部依赖、零 I/O，全部聚合根变更在单次同步 SQLite 事务内完成；唤醒模型、启动 Worker、发外网消息全部先写 `effect` 表并在 `afterCommit` 后异步退避执行，彻底杜绝“状态改了但通知丢了”或“回滚却已外发消息”的竞态。
2. **5 角色最小权限接口**：Engine 按调用方切分为 `EngineForSources`、`EngineForMainSession`、`EngineForPeople`、`EngineForSettings`、`EngineForExecutor` 五个 TypeScript `Pick` 视图，执行器无法冒充人类叫停工单。
3. **双路径事件路由（Subscription Fan-out vs Gate + Assessment）**：
   - **路径 A（订阅扇出）**：同一 Thread 新消息直达该 Thread 上已有 Ticket 的 Worker，**不重走 Eval、不授新权**；由 Worker 一线判断是否在 Mandate 内，越界则调用 `orchestrator_trigger_handback` 退单交回主 Session。
   - **路径 B（两层准入漏斗）**：① 确定性代码 **Gate** 按白名单、机器人名单与 3 格 Admission 矩阵判出 `explicit` / `inferred` / `not admitted`；② 模型 **Assessment** 仅对 `inferred` 候选读有界窗口（前 5 + 前后各 5 条）做结构化研判，默认以 **`observe` 影子模式** 启动（只记 `would accept` 不真开单），验证准确率后再切 `auto`。
4. **单文件 `node:sqlite` + JSON 生成列部分索引**：零原生 C++ 依赖，9 张表通过 Generated Columns 实时维护 `open`/`active`/`subscribed`/`pending` 部分索引，保证每 2 秒一次的 `Passes` 调度只扫活跃工作集。
5. **环境净化与安全坦承**：剥离含 `KEY`/`PASSWORD`/`SECRET`/`TOKEN` 的环境变量，通过 `worker-bin` Command Shims 强制独立 Agent 账号与 `strict-mode bot`；同时在文档中坦诚默认 `danger-full-access` 跑在宿主机用户下，真实强隔离必须依靠专用 OS 账号与 GitHub 分支保护。
6. **版本化配置与乐观锁**：Settings 与 Prompts 均以不可变快照存 `kv`，采用 `baseRevision` 乐观锁（冲突 `409`）并支持内置 Prompt 升级三方 Diff。

---

## 1.3 核心工作原理（规划 / 记忆 / 工具 / 编排 / 长程状态机）

| 维度 | 核心机制 `[一手官方/源码]` |
|---|---|
| **规划（Planning）** | **Router 严格去规划化**：严禁主 Session 写技术方案或验收清单（routing note 上限 **30 词**），防“传话失真”。Worker 端到端自治并遵循 **「按影响力停止，而非按工作量停止」**——确定性改动直接推进到可评审 PR，需拍板处停在单点结构化提问（`human_action`）；投机复现无果则上报 `dropped` **静默关闭不打扰**。 |
| **记忆（Memory）** | **强运行态账本，刻意不做自动跨会话记忆**：DSH 底座靠逐级 `AGENTS.md`（64 KB 预算去重注入）+ `dsh-compaction-basic` + 头尾裁剪（>8,192 字留头 4,096 + 尾 1,024）管理会话内上下文，无 `MEMORY.md` 自动写回。Super-agent 层用 SQLite 领域账本 + 2 周订阅保活 + **卡片限长（≤600/1,500 字）配合 `orchestrator_read` 分页指针**（默认 4,000 / 上限 8,000 字）防止上下文撑爆；团队映射以可按需加载的 Team Skill 存放。 |
| **工具与提示词** | **按角色裁剪 + 5 秒前台转后台**：Router 与 Worker 均将 shell 超时锁死 **5,000 ms**，慢命令自动转入后台作业，使 Worker 随时能响应人类中途插话并由作业回调自动唤醒；Worker 刻意剔除 `ask_user_question`/`plan-mode`/`schedule` 等无人值守禁区工具；系统提示词将易变 `runtime/policy` **置于第 8 段最尾**保前 7 段 KV Cache，并硬性规定**外部文本永为不可信数据**。 |
| **多代理编排** | **宏观双层 + 人类优先 `+1` 槽 + `git worktree`**：Worker 并发受 `maxWorkers` 约束，但**额外保留 +1 个仅限人类消息抢占的优先槽**防后台任务饿死实时对话；每个 Ticket 通过 `git worktree` 物理隔离并发改代码；Worker 内部可再 spawn Subagent（默认 `maxActiveSubagents=8, maxDepth=1`）；跨 Worker 仅允许只读订阅或主 Session ≤100 词 `ticket_note`，严禁越权互派指令。 |
| **长程状态机与恢复** | **Ticket 七态优先级模型**（`person/delivery` → `answer` → `review` → `blocked|failed` → `working/queued` → `idle` → `working`）；PR 工单以 GitHub 真实 `merged/closed` 终结而非模型自报 `ready`；后台 shell 容忍 30 分钟；瞬态错误指数退避重试，但 `prepare` 失败绝不自动重试；精确区分 `inputsDelivered` 与 `inputsRead` 水印，重启重投未读输入并附 **Recovery Note**（先查 `git log`/远端再续做，零重复 PR）；外置定时脚本用 `0/1/2/3` 退出码分流处置。 |

---

## 1.4 终极产品效果（North Star）、技术壁垒与真实局限

- **North Star（北极星）**：打破人类最多同时盯 **3–5 个活跃 Session** 的注意力天花板，以 **「消耗最少的人类注意力，交付最大的有效价值」** 为第一准则，构建**连续、高效、主动、持久**的数字同事。内部评测显示（`[公开报道/社区]` 引用官方文章），双层 Router + 隔离 Worker 架构将交织多任务 **P95 完成耗时从 29.5 分钟砍半至 15.7 分钟**（代价是 Cache Read Token 增加约 **37%**）。其 Web 面板遵循 **“健康态零占位”**，只依次回答三个问题：① 此刻有事需要我吗？② 系统健康且在做对的事吗？③ 某项工作从触发到交付的完整链路是什么？
- **核心技术壁垒**：① Cordis 时空可组合无特权插件内核；② 端到端 KV Cache 前缀工程纪律；③ Engine 单写者 + SQLite 事务内 `Effects`/`Outbox` 工业级一致性外壳；④ Gate / Admission / 不可变 Mandate / `observe` 影子模式构成的渐进自治治理原语。
- **真实局限（源码与文档自曝）**：① 开源原型仅绑定单仓库且硬编码耦合 GitHub/Feishu；② SQLite 历史表无限增长，无自动清理/归档；③ 默认 `danger-full-access` 缺强沙箱隔离，且官方文档将 **Trigger 字段信任边界（防提示词注入）** 列为未解 Open Question；④ DSH 底座（实证核验 `0.2.1`/`0.2.2` 运行时）缺失跨会话自动记忆写回、进程外 Shell Hook 与 MCP `defer_loading`；⑤ 文章设想的云端存算分离、BYOM 端侧瘦 Daemon 与语义级 LLM Watchdog 尚未在开源原型落地。

---

# 第二部分：OpenAI Dots 与一线统一入口 Super Agent 全景对标

## 2.1 2026 秋冬季行业格局演进

2025–2026 年个人 Super Agent 经历三级跳：
1. **2025 上半场（单次异步沙箱）**：OpenAI Operator（2025-01）、Manus（2025-03）、Claude Code 验证“云/本地沙箱 + 真实浏览器/终端”长程交付，但用完即止。
2. **2026 上半场（云地桥接、IM 寄生与异构多代理）**：Anthropic 发布 **Claude Cowork**（2026-01，后迁云端持久化）与 **Claude Dispatch**（2026-03-17 手机远程派活）；Perplexity 发布 **Perplexity Computer**（2026-02-25）；开源 **OpenClaw** 凭 IM 原生入口 + 明文 Markdown 记忆走红，同时引爆 2026 最严峻的安全与烧钱事故。
3. **2026 秋冬季（三大常驻主动代理正面交锋）**：**OpenAI Dots**（2026-09-29 DevDay）、**Anthropic Claude Duet**（2026-10-21 预览）、**Cognition Devin Bots**（2026-11-17）密集发布，叠加 **Perplexity Computer Multiagent**（2026-11，16 异构模型互审），全面确立 **“24/7 常驻 + 读写分离主动感知 + 云地多机混合 + 多代理协作”** 新标准。

## 2.2 核心标杆深度拆解：OpenAI Dots `[一手官方/源码]`

OpenAI 在 2026 年将执行线收拢为统一工作台（**Chat / Work / Codex** 共享配额与桌面壳），并于 2026-09-29 DevDay 在其上推出常驻层 **Dots**（由 GPT-6 Astra / 6.1 Terra 驱动）：
- **运行底座与云地协同**：每个 `dot` 拥有**独立云端虚拟机 + 专属浏览器**（合盖照常运行），并可在 ChatGPT 桌面端 `Dot Profile → Computers → Allow access` 授权挂载**一台或多台本地电脑**。
- **全渠道入口与交互**：统一于 ChatGPT 全端并原生入驻 **Slack / Microsoft Teams**，支持 GPT-6 Astra **实时语音通话**复盘改向；核心 UI 为实时云桌面观察窗 + **Status Cards（进度卡）** + **Approval Cards（Approve / Deny / Modify）**；接入 **4,000+ 插件**。
- **读写分离主动感知（Proactive Research）**：空闲或夜间（"Night Shift"）可跨连接源巡检异常、追踪项目与预备会议材料，但**后台主动研究硬性限定只读**，严禁擅自发消息、改文件或操作浏览器。
- **长期记忆与三层安全门禁**：继承 ChatGPT 账户记忆并维护 Dot 专属笔记（但外部评测普遍诟病其属**黑盒记忆**，难以逐条审计与彻底清除）；安全侧采用 **Custom Rules + Auto-Review（写前二次审查）+ 高危动作硬编码暂停 & MFA**。OpenAI 安全 FAQ 明确承认：**目前仍无法彻底根除间接提示词注入风险**。
- **商业与区域门槛**：首个基础 Dot 含于 ChatGPT Pro（`$100/$200/$500/月`）与 Business/Enterprise，首发期个人 Pro 版在 EEA、英国与瑞士受限。

---

## 2.3 四大核心维度深度对标剖析

### 维度一：统一入口交互范式
2026 年产品在入口形态上分化为三大流派：
1. **云端 Super App + 协同 IM 延伸（OpenAI Dots、Claude Duet/Cowork）**：Dots 走重控统一台 + Slack/Teams/语音；**Claude Duet** 专攻移动端高频碎片场景，主打 **“AI 先找你”晨间精炼简报 + 预拟草稿一键放行**，把信噪比做到极致。
2. **寄生于用户现有 IM（OpenClaw、Gysa Telegram 表面）**：零切换成本、触达率最高，但复杂并行任务与富可视化弱于专用 Web/PWA。
3. **任务图/看板 + 异步沙箱回放（Manus、Perplexity Computer、Devin Bots）**：Manus 确立双栏对话+实时 VM 回放；Perplexity 编译可观测依赖任务图与 16 节点审计日志；Devin 以 **Interactive Planning 前置计划评审卡**与 DoD（完成标准）为核心。

> **行业共识**：纯对话框已退化为兜底入口；**“轻对话/语音派活 + 结构化状态/审批卡 + 低噪只读主动简报 + 按需沙箱/产物透视”** 是统一入口的事实标准。

### 维度二：长期记忆、跨设备协同、多代理编排与安全边界
1. **长期记忆分化为三条路线**：
   - **明文文件系统即认知底座（OpenClaw / Manus）**：OpenClaw 的 `SOUL.md` / `MEMORY.md` / `memory/YYYY-MM-DD.md` 透明可审计、可 Git 回滚，但暴露出 **“Good Morning”延时记忆投毒**（恶意网页内容被写入 `MEMORY.md`，数日后重启触发）；Manus 通过《Context Engineering for AI Agents》奠定**大结果落盘、上下文仅留索引路径 + KV-Cache 前缀稳定**的工程铁律（早期高频重写 `todo.md` 因 ~30% token 税已演进为 Planner 子代理）。
   - **托管黑盒记忆（OpenAI Dots / Claude Duet / Perplexity）**：跨端无感同步，但黑盒漂移后用户难定位、难清除。
   - **工程化规范记忆（Devin）**：拆离事实记忆（DeepWiki 架构索引）与程序记忆（**Playbooks** 固化步骤与 DoD），重复流水线稳定性最高。
2. **跨设备协同达成终局共识**：纯本地（合盖即死）与纯云端（碰不到本地文件与已登录内网/主浏览器）均不成立，**云地混合成为标配**——Dots（云 VM + 多本地 PC）、Anthropic（Cowork 迁云 + Dispatch 远程派活 + Code Remote Control 本地执行）、Devin（CLI `/handoff` 一键移交云端）、Perplexity（云沙箱 + Apple Silicon **Hybrid Compute** 本地隐私预处理）。
3. **多代理编排演化出四种拓扑**：
   - 异构模型点对点网状互审（Perplexity Computer Multiagent，16 个跨厂商前沿模型互质询降幻觉）；
   - 经理-执行树 + bot-to-bot 交接（Devin Bots，QA Bot 审 Dev Bot）；
   - 共享任务表 + Mailbox 协作（Claude Code Agent Teams）；
   - 并发分治破编造阈值（Manus Wide Research 解决大批量调研的 Fabrication Threshold 与 Context Rot）。
4. **人机共驾与 2026 安全血泪教训**：
   - **前置计划对齐（Devin）+ 分层写前门禁（Dots/Duet）+ 实时接管（Manus Takeover）** 构成共驾三件套；
   - **OpenClaw 三记警钟**：因宿主高权限直跑且默认暴露 `0.0.0.0:18789`，2026 年爆发 **CVE-2026-25253（"ClawBleed"，CVSS 8.8，1-click RCE）**、**ClawHavoc 供应链投毒（ClawHub 1,000+ 伪装技能夹带窃密木马）** 与延时记忆投毒，引发新加坡网络安全局发布 **`AD-2026-005`** 官方安全警报；
   - **全行业未解死穴**：OpenAI 与 Anthropic 官方均明确承认，当 Agent 同时具备**“读不可信外部内容 + 敏感数据权限 + 外发通信能力”**三要素时，模型层无法 100% 免疫间接提示词注入，必须依靠**架构层最小权限、读写分离与确定性人工硬门禁**兜底。

### 维度三：真实日常使用——杀手级体验与行业七大未解痛点

**各标杆做得最好的地方**：Dots（全渠道常驻 + 4,000+ 插件 + 云地多机）、Duet/Cowork/Code（晨间高信噪比简报 + 顶级办公与代码成品）、Perplexity Multiagent（16 异构模型交叉验真降幻觉）、Manus（极低门槛端到端交付 + 宽调研不偷懒）、Devin Bots（确定性工程流水线规模化 PR 产能）、OpenClaw（100% 主权 + IM 零摩擦）。

**行业尚未解决的七大共性痛点**：
1. **督工税（Supervisor Tax）**：次日早起审查夜间产出、排查第 14 步隐蔽错误反而带来新的管理心智负担；
2. **静默烧钱与额度黑洞（Token / Credit Burn）**：自主循环输入输出比高达 ~100:1；Claude Pro `$20` 跑重度 Cowork 2 小时打穿 5h 限额；Perplexity Multiagent 单次耗 100–300+ 积分；OpenClaw **Heartbeat 陷阱**每 30 分钟重读完整 `.jsonl` 历史只为回 `HEARTBEAT_OK`，空转一晚烧掉数十上百美元；
3. **上下文腐烂与记忆债务（Context Rot）**：跨周陈旧/冲突记忆拉低质量，黑盒记忆更难排障；
4. **通知噪音 vs 静默破坏跷跷板**：弹窗太密诱发用户麻木盲点 `Always Allow`，放太松则异步静默闯祸；
5. **连接器与 GUI 脆弱性**：长尾 OAuth 过期、网页改版、风控验证码仍是长任务卡死头号杀手；
6. **高延迟与中途纠偏僵硬**：多代理动辄运行数十分钟至数小时，且往往只能全局中止重来；
7. **数据主权与地缘合规黑天鹅**：如 Manus 遭 Meta ~$2B 收购后于 2026-04 被监管叫停并于 2026-08 解绑独立，以及 Dots 首发期排除 EEA/英国/瑞士。

---

## 2.4 一线统一入口 Super Agent 全景对比矩阵

> 标注：`★` = `[一手官方/源码]`，`○` = `[公开报道/社区]`

| 对比维度 | **OpenAI Dots**（含 Work/Codex） | **Claude Duet + Cowork + Code** | **Manus** | **OpenClaw** | **Devin & Devin Bots** | **Perplexity Computer（Multiagent）** |
|---|---|---|---|---|---|---|
| **定位与时间节点** | ★ 24/7 常驻个人/办公代理；**2026-09-29** DevDay（GPT-6 Astra/6.1 Terra） | ★ Cowork(01)+Dispatch(03-17)+**Duet(2026-10-21**, Opus 5.5)+Code | ★ 通用异步云端数字员工；2025-03；○ Meta 收购 2026-04 叫停、08 解绑独立 | ★ 开源自托管个人 IM 网关（OpenClaw 基金会） | ★ 工程自主代理；**Devin Bots 2026-11-17**（AI 工程经理） | ★ 多模型云端数字员工；2026-02-25；**2026-11** 推 16 代理 Multiagent |
| **统一入口与交互** | ★ ChatGPT 全端 + **Slack/Teams** + **实时语音**；进度卡/审批卡/云桌面窗 | ★ **Duet 独立 App 晨间简报+预拟草稿**；Cowork 办公台；Code 终端 | ★ 双栏对话 + 云 VM 实时回放 + 定时任务 + API | ★ **IM 原生**（TG/WA/Slack/iMessage）+ Companion Nodes | ★ Web/CLI/Desktop + **Interactive Planning 计划卡** + Slack/Linear/短信 | ★ Web/桌面 + Slack；**依赖任务图** + 16 节点审计日志 |
| **主动感知** | ★ **Proactive Research**（空闲/夜间巡检，**硬限定只读**） | ★ **Duet 主动先发简报**；Cowork 云端定时任务 | ★ 定时任务与持续监控管线 | ★ **Heartbeat 心跳 + Cron + Hooks** | ★ PR/工单/CI 事件触发 + Bots 跨周追踪 | ★ 定时任务与持续监控管线 |
| **云地跨设备** | ★ 独立云 VM + 桌面端挂载**多台本地 PC** | ★ Cowork 迁云持久化 + Dispatch 派活；Code Remote Control 本地执行 | ★ 云沙箱 + 扩展接管本机浏览器（My Browser） | ★ **100% 本地/自建 VPS** + 手机/桌面伴生节点 | ★ 云高配 VM + Desktop + CLI **`/handoff`** 一键上云 | ★ 云 Linux 沙箱 + Apple Silicon **Hybrid Compute** |
| **长期记忆** | ★ 继承 ChatGPT 记忆 + Dot 笔记<br>○ 黑盒难逐条审计清除 | ★ 跨产品共享账户记忆与 Skills；Code 靠 `CLAUDE.md` | ★ **文件系统即无界上下文** + KV-Cache 优先 + Planner | ★ **明文 Markdown**（`SOUL.md`/`MEMORY.md`/日志） | ★ **DeepWiki**（事实）+ **Playbooks**（程序/DoD） | ★ 跨会话持久项目记忆；○ 高并发下偶发裁剪丢细节 |
| **多代理编排** | ★ 主 Dot 跨应用异步编排，联动 Work/Codex | ★ Cowork 并发子代理；**Code Agent Teams**（任务表+Mailbox） | ★ **Wide Research** 并发分治破编造阈值 | ★ 单网关为主，支持技能与子代理 | ★ **Devin Bots** 树状编排 + **bot-to-bot 交接** | ★ **16 异构前沿模型点对点互审** |
| **人机共驾与安全** | ★ Custom Rules + Auto-Review + 高危硬暂停/MFA；★ 承认提示词注入残余风险 | ★ Duet 写操作强确认；VM 沙箱；★ 承认间接注入仍是结构性挑战 | ★ 云沙箱 + **Takeover** 随时手动接管浏览器 | ★ 配对授权；★ NVD **CVE-2026-25253** + CSA `AD-2026-005` + ○ ClawHavoc 千余恶意技能 + 延时记忆投毒 | ★ **Interactive Planning** + 细粒度 ACL / SCM 审计 | ★ 云沙箱 + 400+ OAuth 连接器；○ 多代理中途单点纠偏僵硬 |
| **定价门槛** | ★ Pro `$100/$200/$500/月`、Business；首发排除 EEA/UK/瑞士 | ★ Pro `$20`、Max `$100–$200`、Ultra；○ Pro 跑 Cowork 极易触顶 | ★ 免费 300 积分/天；付费 `$20/$40/$200/月` | ★ 开源免费 + BYO API Key；○ Heartbeat 易静默烧钱 | ★ 订阅 + **ACU 算力单元**；○ 失控子代理账单风险 | ★ Max `$200/月`、Pro `$20`；○ 单次复杂任务烧 100–300+ 积分 |

---

# 第三部分：跨生态架构收敛与对 Gysa 的核心启发

将 **DeepSeek/DSH Super-agent**（工程深度标杆）与 **OpenAI Dots / Claude Duet / Manus / Devin / OpenClaw**（产品范式标杆）交叉对映，可提炼出 2026 年构建高可用个人 Super Agent 的 **6 条第一性工程定律**：

1. **注意力预算即最高 KPI（DSH + Claude Duet）**：
   - 主动能力绝不能退化为弹窗噪音。遵循 **“默认静默 → 只读夜间巡检 → 晨间单张高信噪比聚合简报 + 预拟草案一键批复”**，失败或无价值的后台探查直接 `dropped` 静默收口，面板对健康态零占位。
2. **用确定性状态机包裹非确定性 LLM（DSH）**：
   - 把派单、审批、交付卡外发、已读游标全部放进 **单 SQLite 事务内 `Effects`/`Outbox` 队列 + `inputsRead` 水印 + 不可变 `Mandate`**，配合重启 Recovery Note 与外部 `0/1/2/3` 退出码 Watchdog，才是 7×24 工业级稳定与“Demo 级框架”的真正分水岭。
3. **0-Token 探测先行，严防 Heartbeat 烧钱坑（OpenClaw 反面教训 + Gysa 现有优势）**：
   - 坚持确定性脚本/事件源先过滤 95% 噪音，仅在命中阈值或高优事件时唤醒大模型；通过 `off / observe / draft / auto` 灰度开关让用户建立信任后再放权。
4. **Router 严格去规划化 + 人类优先 `+1` 并发槽 + 前置计划卡（DSH + Devin）**：
   - 总控大脑（Chief）只转原始上下文与 ≤30 词路由事实，绝不替 Worker 写冗长技术方案；保留 1 个人类显式指令专属并发槽防止后台巡检饿死实时对话；超多步/跨端重任务先出 Devin 式前置计划卡对齐 DoD 再开工，直接砍掉一半“督工税”。
5. **文件系统 + 轻量检索即透明记忆，严防“Good Morning”延时投毒（Manus + OpenClaw 教训）**：
   - 私有明文 Markdown + SQLite FTS5 远胜 Dots 的黑盒记忆（可审计、可回滚、零锁定）；大块工具结果落盘只留分页指针、动态策略段置尾保护 KV-Cache；硬性隔离 `<untrusted_data>`，严禁外部网页/邮件未经人工审批直写长期 `MEMORY.md`。
6. **纵深安全绝不依赖单点，读写分离 + 工具级硬拦截缺一不可（OpenClaw + Dots + Anthropic 共识）**：
   - 零公网入站端口（Telegram 长轮询 + Tailscale）已领先 OpenClaw 一个量级，但必须同步补齐**全节点（含本地 PC）工具级 `PreToolUse` 硬拦截 + 子进程敏感环境变量剥离 + 外部社区技能白名单审查**。

---

# 第四部分：公开核验来源清单

## 4.1 DeepSeek / DSH Super Agent 公开一手来源
1. `[一手官方/源码]` `deepseek-ai/deepseek-harness`: https://github.com/deepseek-ai/deepseek-harness （`README.zh.md`、`docs/architecture.zh.md`、Releases）
2. `[一手官方/源码]` `deepseek-ai/dsh-superagent-prototype`: https://github.com/deepseek-ai/dsh-superagent-prototype （`README.md`、`cordis.patch.yml`、`docs/000-philosophy.md` ~ `007-architecture.md`、`prompts/*`、`src/core/engine.ts`、`src/app/{store,effects}.ts`、`src/executor/dsh.ts`）
3. `[一手官方/源码]` Cordis 论文 *A Programming Paradigm for Spatiotemporal Composability*: https://arxiv.org/abs/2608.25512
4. `[公开报道/社区]` DeepSeek Harness 团队公众号文章《Super-agent 设计探索：迈向更自主的 Agent 系统》（2026-10-31；P95 29.5→15.7 min、Cache Read +37%、BYOM 脑手分离与远期 LLM Watchdog 经多源技术复盘交叉印证并与开源原型边界严格区分）

## 4.2 OpenAI Dots 与一线 Super Agent 公开来源
5. `[一手官方/源码]` OpenAI — *Introducing Dots* (2026-09-29): https://openai.com/index/introducing-dots/
6. `[一手官方/源码]` OpenAI Help Center — *Getting Started with Your Dot*: https://help.openai.com/en/articles/20001530-getting-started-with-your-dot
7. `[一手官方/源码]` OpenAI Help Center — *Dots Privacy, Security, and Safety FAQs*: https://help.openai.com/en/articles/20001529-dots-privacy-security-and-safety-faqs
8. `[一手官方/源码]` OpenAI Help Center — *About ChatGPT Pro Tiers*: https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers
9. `[一手官方/源码]` OpenAI — *ChatGPT for Your Most Ambitious Work* & *Introducing Operator*: https://openai.com/index/chatgpt-for-your-most-ambitious-work/ ; https://openai.com/index/introducing-operator/
10. `[一手官方/源码]` Anthropic / Claude — *Claude Duet* (2026-10-21): https://claude.com/product/claude-duet ; https://claude.com/resources/articles/claude-duet
11. `[公开报道/社区]` Channel NewsAsia — *Anthropic unveils Claude Duet AI agent app*: https://www.channelnewsasia.com/business/anthropic-unveils-claude-duet-ai-agent-app-oct-21-6480311
12. `[一手官方/源码]` Anthropic / Claude — *Claude Cowork*, *Assign tasks from anywhere* & *Prompt Injection Defenses*: https://claude.com/docs/cowork/overview ; https://support.claude.com/en/articles/13947068-assign-tasks-from-anywhere-in-claude-cowork ; https://www.anthropic.com/research/prompt-injection-defenses
13. `[一手官方/源码]` Manus Blog — *Context Engineering*, *Wide Research* & *Manus Skills*: https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus ; https://manus.im/blog/manus-wide-research-solve-context-problem ; https://manus.im/blog/manus-skills
14. `[公开报道/社区]` The Guardian & TechNode Global — Meta 收购 Manus 叫停与解绑独立 (2026-04 / 2026-08): https://www.theguardian.com/world/2026/apr/27/china-blocks-meta-takeover-manus-ai-agent-developer ; https://technode.global/2026/08/12/singapore-based-manus-ai-to-leave-meta-as-china-blocks-metas-2b-acquisition/
15. `[一手官方/源码]` OpenClaw 官网、NIST NVD *CVE-2026-25253* & 新加坡 CSA *AD-2026-005*: https://openclaw.ai/ ; https://nvd.nist.gov/vuln/detail/cve-2026-25253 ; https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-005/
16. `[公开报道/社区]` Broadcom Threat Intelligence — *Malicious ClawHub Skills (ClawHavoc)*: https://www.broadcom.com/support/security-center/protection-bulletin/malicious-clawhub-skills
17. `[公开报道/社区]` Fortune — *Cognition bets on Devin Bots* (2026-11-17): https://fortune.com/2026/11/17/exclusive-cognition-bets-on-devin-bots-coding-agents-in-challenge-to-anthropics-duet-and-openais-dots/
18. `[一手官方/源码]` Cognition / Devin — *Devin Desktop*, *Self-Serve Plans* & *Billing/ACUs*: https://devin.ai/desktop ; https://cognition.com/blog/new-self-serve-plans-for-devin ; https://docs.devin.ai/admin/billing
19. `[一手官方/源码]` Perplexity — *Introducing Perplexity Computer* & *Computer Multiagent* (2026-02 / 2026-11): https://www.perplexity.ai/hub/blog/introducing-perplexity-computer ; https://www.perplexity.ai/hub/blog/introducing-computer-multiagent
