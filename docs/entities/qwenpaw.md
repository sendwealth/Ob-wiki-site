---
title: QwenPaw
created: 2026-12-21
updated: 2026-12-21
type: entity
tags: [ai, project, active, platform]
sources: ["agentscope-ai/QwenPaw 源码浅克隆（main@81fe928，2026-12-21）", https://github.com/agentscope-ai/QwenPaw, https://qwenpaw.agentscope.io/docs/, https://pypi.org/project/qwenpaw/]
confidence: high
---

# QwenPaw

> AgentScope 团队开源的"个人 AI 助理工作站"（Qwen Personal Agent Workstation，Apache-2.0，前身为 CoPaw）。Python 后端加 React 控制台、Textual TUI 和 Tauri 桌面端，部署在自己的机器上，通过钉钉、飞书、微信、Discord 等 IM 渠道对话，能做什么由 Skill 和插件决定。agent 循环直接复用 AgentScope 2.0.10；人格文件和技能元数据沿袭 OpenClaw 的约定。

---

## 定位

- **是什么**：一个常驻的本地服务。装好后 `qwenpaw app` 起服务，Console 开在 `http://127.0.0.1:8088`；`qwenpaw` 直接进 TUI；也有 Tauri 桌面端。
- **给谁用**：个人和小团队。配置、记忆、技能都在本地工作区，官方称不上传数据。
- **规模（2026-12-21）**：`src/qwenpaw/` 1226 个 Python 文件约 43.2 万行，分 36 个一级子包；测试 1125 个文件约 44.2 万行；另有 2133 个 TS / TSX 文件。最大的子包是 `plugins`（5.2 万行）、`providers`（2.1 万）、`app`（1.7 万）、`cli`（1.6 万）、`agents`（1.2 万）。
- **版本与节奏**：PyPI 最新 2.3.1（2026-12-15），自 2026-04-09 的 1.1.0a1 起共 103 个发布；仓库 HEAD 是 2026-12-21，版本号已到 2.3.2b1，PR 编号到 #9199。前身名为 CoPaw，`copaw` 命令和 `~/.copaw` 目录仍兼容。star 数未能核实（GitHub API 限流）。
- **注意**：`qwenpaw init` 会上报匿名使用数据（版本、安装方式、操作系统、有无 GPU），每个版本一次；交互式安装会询问，`--defaults` 则自动同意。

## 整体架构

```
 钉钉 · 飞书 · 微信 · Discord · Telegram …       Console(React)   TUI(Textual)   桌面端(Tauri)
 ── 18 个官方渠道插件，各自独立进程 ──┐              └───────────────┴──────────────┘
                                      ▼                            │ HTTP + SSE，默认 127.0.0.1:8088
      channel_protocol / drivers → UnifiedQueueManager → FastAPI app（约 50 个路由模块）
                                                            │
                                   Runtime.run()：8 阶段编排（Envelope · AgentBuilder · AgentExecutor）
                                                            │
            QwenPawAgent（继承 AgentScope 的 Agent） ←→ Provider 层（31 个提供方 · 路由 · 回退 · 限速）
                │  每个工具调用都经 PolicyGuardedTool
                ▼
    Access Policy（allow / deny / ask）→ Tool Guard / File Guard → Sandbox（Seatbelt · bwrap · Landlock · AppContainer）
                │
   ┌────────────┼──────────────┬──────────────────┬───────────────┐
 Skills         Memory         Plugins            Harness         Hooks / Modes
 SKILL.md   Scroll 上下文 · history.db · ReMe   19 种注册点 · 独立进程   Codex / Qoder   可插入的生命周期钩子
```

- 插入点只有两类：`Runtime` 的注释写明，除 build 和 execute 两步外，所有可插入功能都住在注册到工作区 `HookRegistry` 的 `LifecycleHook` 和 `AgentMode` 里。

## 一条消息的旅程

1. IM 消息到达渠道插件。官方渠道都是插件，各自跑在独立进程里，经宿主批准的 ingress 转发进主进程，排进 `UnifiedQueueManager`。
2. `ChannelManager` 取出一批，调用 `Runtime.run()`。每个工作区一个 `Runtime`，每个请求走 8 个阶段：`Envelope` 是 SSE 状态机，`AgentBuilder` 按请求组装 agent，`AgentExecutor` 把回复流包上心跳（25 秒一次）。
3. 人格取自工作区的 `AGENTS.md`、`SOUL.md`、`PROFILE.md`，首次运行还会注入 `BOOTSTRAP.md` 的引导提示。
4. 模型调用走 Provider 层：`select_primary_model` 选模型，外面包回退（`FallbackChatModel`）、重试（`RetryChatModel`）和限速（`LLMRateLimiter`）。
5. 工具调用一律先过 `PolicyGuardedTool.check_permissions`：策略给出 allow、deny 或 ask。ask 变成审批单，默认 300 秒超时，用户在对话里 `/approval approve|deny`，也可在 Console 或经 ACP 处理；shell 命令在沙箱里执行。
6. 回复原路回到 IM。这一轮对话同时写穿到 Scroll 上下文，完整记录存进 `sessions/*.json`，再导入 `history.db`。

## 核心概念

| 概念 | 含义 |
|---|---|
| 工作区 | `~/.qwenpaw`（旧安装沿用 `~/.copaw`）：`config.json` 是主配置，`workspace/agent.json` 是人格配置，`sessions/` 存对话；密钥目录是 `~/.qwenpaw.secret` |
| 人格文件 | `SOUL.md`、`AGENTS.md`、`PROFILE.md`、`HEARTBEAT.md`、`MEMORY.md`、`BOOTSTRAP.md` 等，agent 可读写；仓库自带 en / zh / id / ru 模板 |
| Skill | 一个目录一份 `SKILL.md`，frontmatter 有 `name`、`description`、`metadata.qwenpaw.emoji`、`requires`；按文件签名热加载。内置 16 个技能（中英各一），如 cron、pdf、docx、xlsx、pptx、browser、mailbox、make-skill、multi_agent_collaboration |
| 模式 | Default（普通 ReAct）、Coding（`run_code` 用 Python 批量调工具，跑在独立沙箱进程）、Mission（按 ralph 约定把状态写成文件的长任务）、Goal（评分器确认才算完成，类似 Codex 的 /goal）、Advisor（强模型规划，便宜模型执行） |
| 自定义循环 | 用闸门拼停止条件：Iteration、DoomLoop、TokenBudget、Timeout、ToolCallBudget 和两种 Rubric，最多 20 个，可绑定斜杠命令 |
| 三层记忆 | 活跃上下文（`ScrollContextManager`，逐轮写穿，中段淘汰成上下文内的索引）、逐字历史（`history.db`）、ReMe 知识库（Markdown，可搜索可编辑） |
| Provider | 模型目录 `providers/data/index.json`（2026-12-09 版）收录 31 个提供方；"QwenPaw Local" 是管理 llama.cpp 服务端的提供方插件 |
| Harness | 把外部 coding agent 接成后端，现有两个：Codex（经 app-server）和 Qoder；QwenPaw 的技能和 MCP 配置会投影过去 |
| PawPort | 从 Codex / Qoder 迁入会话、技能、MCP、定时任务和记忆文件 |
| PawApp | 带前端的插件应用（看板、Creator、Data），跑在受管的 sidecar 服务里 |

## 五层安全

- **Sandbox**：macOS 用 `sandbox-exec`，默认拒绝；Linux 优先 bubblewrap，回退 Landlock（内核 ≥ 5.13），Windows 用 AppContainer 或受限令牌。`runtime_boundary.py` 按内核状态判断进程是否已处在容器隔离里，是的话不再套一层。
- **Tool Guard**：一份内置规则 `dangerous_shell_commands.yaml`（24 条），加规则守卫和专看混淆的 `ShellEvasionGuardian`。等级 STRICT / SMART / JEV / AUTO / OFF：STRICT 全部审批，SMART 中危以上审批，JEV 在 SMART 之上加决策模型预审，AUTO 只查显式列出的工具。
- **File Guard**：`FilePathToolGuardian` 默认拒绝访问密钥目录；沙箱的默认拒绝列表还包括 `~/.ssh`、`~/.aws`、`~/.gnupg`、`~/.kube`、`~/.git-credentials` 等。
- **Skill Scanner**：技能启用前扫描，8 类签名文件（提示注入、数据外传、硬编码密钥、命令注入、混淆、社会工程、供应链、越权工具），模式 block / warn / off，白名单按名称加内容哈希。
- **Access Policy**：`governance/policy.py` 的声明式规则，按工具和来源判 allow / deny / ask；`audit.py` 是只追加的 SQLite 审计日志。

代码和文档有三处对不上，以源码为准：(1) `ShellEvasionGuardian` 的各项检查默认全关，文档也写明要逐项打开；(2) bubblewrap 沙箱不隔离网络（没加 `--unshare-net`），注释说网络命名空间是计划中；(3) 技能扫描模式的说明写默认 `warn`，无配置时的返回值却是 `block`。

## 插件与生态

- 插件系统有 19 种注册点：channel、tool、command、cli、extension、hook、stop、shell_backend、workflow、prompt、mode、skills、market、provider、transcription、memory、driver_protocol、harness、app。清单是 `plugin.json`（`id`、`entry.backend` 与 `entry.frontend`、`qwenpaw_version.min`、`sdk.capabilities`）。
- 插件代码跑在独立的受管 worker 进程里，走 JSON-RPC（LSP 式 Content-Length 分帧），每个插件有自己的依赖快照。渠道插件另有一层进程监督和隔离代理。
- wheel 只带四组插件（hub、可选 MCP、provider、transcription），其余按需安装。官方渠道目录 19 项，除内置的 console 外有 18 个渠道插件：telegram、slack、discord、dingtalk、feishu、qq、wecom、wechat、matrix、mattermost、imessage、onebot、azure_bot、xiaoyi、yuanbao、mqtt、voice、sip。
- 市场有四个来源：AgentScope Platform、ClawHub、阿里云、ModelScope。
- 本地模型：QwenPaw-Flash 系列（2B / 4B / 9B / 35B-A3B / 27B，Q4 和 Q8 量化）由 "QwenPaw Local" 插件下载并管理；也支持 Ollama 和 LM Studio。Piccolo 是带 Jev 决策能力的本地小模型。

## 与 OpenClaw 的关系（以仓库自述为准）

- 官网文档在人格一页写明：人格管理机制的设计 "inspired by OpenClaw"；另有一整页功能对比（`website/public/docs/comparison.zh.md`）。
- 技能加载器按 `openclaw` → `qwenpaw` → `clawdbot` 的顺序读 `requires` 元数据（`agents/skill_system/store.py`），兼容 OpenClaw / Clawdbot 技能的元数据写法。
- 市场接了 ClawHub；CI 的 `real-behavior-proof` 工作流注明 "Ported from openclaw's"。
- QwenPaw 本身是独立的 Python 实现，agent 循环建在 AgentScope 上。仓库没有说明更名的时间和原因。

## 项目结构

```
src/qwenpaw/
├── agents/          # QwenPawAgent、提示词构建、中间件、工具；skills/、skill_system/、memory/、acp/、context/
├── runtime/         # Runtime 的 8 阶段编排、SSE、转向、心跳、斜杠命令
├── modes/ loop/     # 五种内置模式；自定义循环的闸门
├── app/             # FastAPI 服务：约 50 个路由模块、渠道管理、审批、邮件、定时任务、MCP
├── channel_protocol/ drivers/    # 渠道契约与驱动适配
├── providers/       # 模型目录、选择、回退、重试、限速
├── plugins/ market/ # 插件发现、加载、SDK、隔离执行；市场
├── sandbox/ security/ governance/   # 四个平台的沙箱；Tool Guard 与 Skill Scanner；策略与审计
├── hub/ remote_access/ tunnel/     # 自托管多用户 Hub、远程接入、Cloudflare 快速隧道
├── cli/（含 tui/）  # qwenpaw 子命令与 Textual 界面
└── config/ checkpoints/ backup/ portability/ browser/ …
console/     # React 控制台与 src-tauri/（Rust）桌面端
website/     # Next 文档站；evaluation/ 是发布评测榜单
plugins/     # 渠道、harness、工具、记忆、应用等插件的源码
e2e/ tests/ deploy/ scripts/
```

## 技术栈

| 类别 | 技术 |
|---|---|
| 运行时 | Python ≥3.11,<3.14；setuptools；分发名 `qwenpaw`，保留别名 `copaw` |
| Agent 框架 | `agentscope==2.0.10`（钉死）；`agent-client-protocol` 0.9–0.11；`mcp` ≥1.28；`reme-ai==0.4.2.0` |
| Web 与任务 | FastAPI、uvicorn（SSE）、APScheduler、Playwright |
| 界面 | React 18、react-router 7、zustand、Ant Design 5、Vite 6、TypeScript 5.8、Less；Tauri 2；Textual 8.2 |
| 模型 | openai SDK、google-genai、llama.cpp（QwenPaw Local 插件）、Ollama |
| 安全 | bubblewrap / Landlock / Seatbelt / AppContainer；keyring |
| 渠道 | dingtalk-stream、lark-oapi、discord-py、slack-bolt、python-telegram-bot、matrix-nio、twilio 等 |
| 可观测 | Langfuse 钩子与中间件 |
| 工具 | pytest（p0 / p1 / p2 标记）、pre-commit（black、flake8、mypy、pylint、prettier、actionlint）、vitest、Playwright |

## 构建与测试

```bash
# 从源码安装：先构建控制台前端，再装 Python 包
cd console && npm ci && npm run build && cd ..
mkdir -p src/qwenpaw/console && cp -R console/dist/. src/qwenpaw/console/
pip install -e ".[dev,test,full]" && pre-commit install
qwenpaw init --defaults && qwenpaw app     # Console 在 http://127.0.0.1:8088
# 检查与测试
pre-commit run --all-files
make quick                                   # tests/unit，用临时工作目录，遇错即停
pytest tests/ -m p0                          # PR 冒烟集
```

- CI 有 46 个工作流。PR 跑 p0，合并前跑 p0 加 p1，夜间跑全量（含 p2、Playwright E2E、vitest）；覆盖率门槛 50%，注释里写明是从 30 分两级抬上来的。
- 发布：一个版本同时产出 PyPI wheel、Docker 镜像、桌面端（Tauri，Windows / macOS / Linux）和插件包，由一个编排流程一起发布，任一失败整体阻塞，由轮值的 Release Duty 执行。

## 设计权衡

1. **复用 AgentScope，不自写循环**：`QwenPawAgent` 继承框架的 `Agent`，只覆写上下文压缩、模型调用、工具执行几处；它把自己的权限模式设成 BYPASS，改用 `PolicyGuardedTool`。代价是 `agentscope==2.0.10` 钉死。
2. **一切可插入**：模式、钩子、渠道、工具、提供方都是注册点，`Runtime` 只保留 build 和 execute 两步直接碰 agent。代价是 `plugins/loader.py` 6320 行、`config/config.py` 4353 行，理解成本高。
3. **瘦身为插件，但基座仍重**：路线图要把非核心拆出去，渠道已经全部是插件；wheel 里仍带着 `reme-ai`、`playwright`、`pywebview`、`onnxruntime` 这些重依赖。
4. **五层安全齐全，默认偏宽松**：等级里的 AUTO 只查显式列出的工具，ShellEvasion 检查默认关，bubblewrap 不隔离网络；Console 默认只绑回环、不开鉴权，绑到非回环地址又没开鉴权时只打印警告。
5. **渠道进程隔离**：每个渠道插件独立进程，经宿主批准的 ingress 转发，一个渠道出问题不拖垮主进程。
6. **SSE 而非 WebSocket**：聊天回复走 fetch 加 SSE，断线重连靠 `replay_store` 折叠回放补齐。
7. **三套界面共用一个 agent**：Console、TUI、桌面端读同一份记忆和技能；TUI 是通过 `qwenpaw acp` 驱动 agent 的，ACP 在这里是内部协议。
8. **设计语言成文**：`design.md` 规定七条原则、品牌色 `#FF7F16`、动效时长和验收门槛（对比度 4.5:1、支持减弱动效）。

## 版本与路线

- 2026-04-09 PyPI 首个发布 1.1.0a1；2026-09-03 v2.2.0 带来自托管多用户 Hub、邮件、统一模型路由和统一市场；2026-11-11 v2.3.0 加入 Piccolo 决策模型、Advisor 模式、Code Mode 和插件系统重构；2026-12-15 v2.3.1 加入移动 Web App、对话分叉和 Linux 桌面包。
- 路线图四项都标"进行中"：发布评测榜单、轻量化代码库、决策模型（Jev）集成、UI / UX 打磨。
- 评测榜单第一期由 GAIA、SpreadsheetBench Verified、SWE-bench Verified、PawBench 各占 25%；网站只收精简的发布摘要，逐题记录留在执行库备查。

## 生态与关联

- 与 [[agentscope]]：QwenPaw 是 AgentScope 团队的产品级落地。`QwenPawAgent` 直接继承框架的 `Agent`，中间件和脱载器也都来自框架；vault 里那页讲的 ReAct 状态机，这里就是它最大的用户。
- 与 [[acp-protocol]]：QwenPaw 既是 ACP 服务端（stdio JSON-RPC），又用 ACP 把外部 agent 接成工具；TUI 也是通过 `qwenpaw acp` 驱动 agent 的。
- 与 [[mcp-protocol]]：MCP 客户端是一等公民，有管理界面，还能把 MCP 配置投影给 Codex / Qoder 这类外部 agent。
- 与 [[claude-code-execution-security]]：思路相近，都是执行前检查、按需审批、沙箱隔离；QwenPaw 额外有技能启用前的扫描和声明式的访问策略。
- 与 [[agent-sandbox]]：QwenPaw 用的是单机内核级沙箱，没有 Kubernetes 那一层。
- 与 [[llama-cpp]]："QwenPaw Local" 就是 llama.cpp 插件，配自家的 QwenPaw-Flash 小模型。
- 与 [[langfuse]]：内置 `LangfuseTraceHook` 和工具 span 中间件，可观测直接接 Langfuse。
- 与 [[reef]]、[[deepseek-harness]]：Reef 管的是"agent 怎么变好"，QwenPaw 管的是"一个助手怎么日常运转"。它的 Harness 插件和 DeepSeek Harness 面对同一件事——把外部 coding agent 接进自己的工作区。
- 评测榜单的 scorer 用了 Harbor（`harbor-gaia@1.0`），和 Reef 的评测是同一个任务框架。生态全景见 [[ai-agent-ecosystem]]。

## 相关链接

- GitHub：https://github.com/agentscope-ai/QwenPaw
- 文档：https://qwenpaw.agentscope.io/docs/
- PyPI：https://pypi.org/project/qwenpaw/
- 仓库内的对比页：`website/public/docs/comparison.zh.md`（QwenPaw 与 OpenClaw 功能对比）
