---
title: AgentScope
created: 2026-12-18
updated: 2026-12-18
type: entity
tags: [ai, project, active, platform]
sources: ["agentscope-ai/agentscope 源码浅克隆（commit 69afb93，2026-12-18）", https://github.com/agentscope-ai/agentscope, https://docs.agentscope.io/, https://arxiv.org/abs/2508.16279]
confidence: high
---

# AgentScope

> 阿里巴巴通义实验室 SysML 团队开源的生产级 agent 框架（Apache-2.0，Python ≥3.11）。2.0 版的形态是"一个统一的 `Agent` 类 + 可插拔构建块 + 自带多租户 agent service"：SDK 层只做 ReAct 循环，把工具、上下文压缩、权限与人工确认、沙箱都做成可替换件；服务层在其上补齐会话持久化、团队协作、定时调度、IM 渠道和 RAG。设计立场是"为越来越 agentic 的模型而设计"——依赖模型自身的推理与工具能力，而不是用严格 prompt 和固定编排去约束它。

---

## 定位

- **是什么**：agent 开发框架，同时也是可直接部署的服务。`uv pip install agentscope` 得到 SDK；`create_app(...)` 一个函数得到 FastAPI 后端，配上官方 Web UI 即可用。
- **规模（2026-12-18）**：`src/` 554 个 Python 文件约 16 万行，其中 `app/` 服务层 6.9 万行；测试 275 个文件约 23 万行，测试代码多于源码。PyPI 最新 2.0.13（2026-12-08），约每 2–4 周发一版。
- **生态位**：与 [[agno]]（全栈 SDK + 运行时）、[[adk-python]] 同属"代码优先"的 agent 框架；相比 [[auto-gen]]、[[crew-ai]] 的多 agent 对话与角色编排，2.0 明显押注"单 agent + 工具 + 中间件"这条主线，团队协作只是其上的薄层。

## 整体架构

```
 IM 渠道（飞书 / Discord / 钉钉）    Web UI（AG-UI / SSE）    实时语音（WebRTC）
        │                                 │                         │
        └───────────────┬─────────────────┴─────────────────────────┘
                        ▼
┌ app/  Agent Service（FastAPI，由 create_app() 装配）
│   router ×20 → service（Chat / Session / SOP / Team / Knowledge / Workspace）
│   manager：SchedulerManager(APScheduler) · WakeupDispatcher · CancelDispatcher
│            BackgroundTaskManager · ChatInputQueue（持久 FIFO）
│   storage：Redis │ SQL（async SQLAlchemy + Alembic，15 张表）
│   message_bus：InMemory │ Redis —— 跨进程共享状态的通道
│   hub：GitHub MCP Registry / ClawHub      rag：blob store + index worker
└──────────────┬────────────────────────────────────────────────────────────
               ▼  ChatService.run() 按会话装配
┌ agent/  Agent（ReAct 状态机）
│   _next_action() → Exit │ Reasoning │ Acting      每一步都过中间件链
│   AgentState：context · reply_context · tool / tasks / permission context
│   事件流：ReplyStart → ModelCall → Text/Thinking/ToolCall 增量 → ReplyEnd
└──────┬───────────────┬─────────────────┬───────────────┬─────────────┬─────
       ▼               ▼                 ▼               ▼             ▼
   tool/           model/          middleware/      permission/   workspace/
   Toolkit         ChatModelBase   RAG·长期记忆      5 种模式      local·Docker
   工具组/MCP/     11 家供应商 +   预算·路由·追踪    4 种行为      E2B·K8s 等
   技能/计划工具   formatter       steering·TTS     bypass_immune 沙箱内 MCP 网关
```

## 核心组件

| 组件 | 要点 |
|---|---|
| `Agent` | `reply_stream()` 异步生成事件与消息，`reply()` 取最终消息，`observe()` 只记录不回复；中断可恢复；结构化输出经内置工具生成 |
| `Toolkit` | Python 函数、MCP client、技能目录统一注册；按"工具组"管理，`ResetTools` 元工具让 agent 自己切换启用的组；内置 Bash / Edit / Read / Write / Grep / Glob 与 TaskCreate / Get / List / Update 计划工具 |
| `ChatModelBase` | 流式与非流式、工具调用、`tool_choice`、推理模型、续写、兜底模型；模型卡片 YAML 记录上下文长度等 |
| `FormatterBase` | 每家供应商一个格式化器，把 `Msg` 列表转成各家 API 的消息格式并估算 token |
| 上下文管理 | token 超过上下文 80% 触发压缩，按 5 字段结构化摘要保留；工具结果超 5 万 token 截断；上下文、工具结果、图片可卸载到 workspace |
| `MiddlewareBase` | 7 个钩子（reply、reasoning、acting、model_call、check_permission、compress_context、system_prompt）；内置 RAG、长期记忆、预算、模型路由、steering、追踪、TTS |
| `PermissionEngine` | 模式 DEFAULT / ACCEPT_EDITS / EXPLORE / BYPASS / DONT_ASK；行为 ALLOW / DENY / ASK / PASSTHROUGH |
| 事件系统 | 二十多种 Pydantic 事件，覆盖文本、思考、工具调用、多模态数据的起止与增量，另有确认、中断、外部执行事件 |
| `WorkspaceBase` | 隔离执行：本地、Docker、Apple Container、Bubblewrap、E2B、OpenSandbox、Daytona、K8s；沙箱内 MCP gateway 统一代理 |
| `TeamPipeline` / `GoalPipeline` | 团队：leader 通过工具调用给成员派活；目标：executor 与 verifier 循环（默认最多 10 轮、3 次重试） |
| `SOP` | 固定顺序的里程碑，每步由 executor 交付、verifier 裁决后才进入下一步（实验性，2026-09 起） |

## 一次回复的执行流程

1. 调用方 `await agent.reply_stream(msgs)`，进入 `on_reply` 中间件链，新建 `ReplyContext`（reply_id、迭代数、结构化输出要求），发出 `ReplyStartEvent`。
2. 循环每轮先调 `_next_action()`（纯只读决策）：上一条消息里有未完成的工具调用 → `Acting`；有调用在等确认 → 直接挂起退出；结构化输出已满足 → `Exit`；否则 → `Reasoning`。
3. `Reasoning` 之前：按需压缩上下文，注入运行时状态（当前时间、任务进度、上下文占用）。
4. 模型流式输出被转成事件；`on_model_call` 中间件可替换或包装模型调用；结束后消息写入 `AgentState.context`。
5. `Acting`：按工具的 `is_concurrency_safe` 把调用切成并发批或顺序批；每个调用先过权限引擎。
6. DEFAULT 模式下的权限判定顺序：deny 规则 → ask 规则 → 工具自检（安全级 ASK 不可被规则覆盖）→ 只读快速放行 → allow 规则 → 兜底 ASK。
7. 判定为 ASK 时发出 `RequireUserConfirmEvent`，回复在此**挂起**而不是结束。调用方之后带着确认结果再次调用 `reply_stream`，从挂起点续跑；外部执行同理。
8. 用户中断转成 `UserInterruptEvent`：未完成的工具调用标记为 interrupted，补一条兜底消息，状态保持可续。
9. 所有工具调用都有结果且模型不再发起调用 → 发 `ReplyEndEvent` 并返回最终 `Msg`。中间件可以吞掉该事件强制再来一轮，但连续两次吞且期间没有进展会抛 `RuntimeError`。

## 持久化与数据模型

- **`AgentState`**（pydantic，8 个字段）：`session_id`、`summary`、`context`、`reply_context`、`permission_context`、`tool_context`、`tasks_context`、`middle_context`。SDK 层不负责存它，服务层按会话落库。
- **存储**：`RedisStorage` 或 `SQLStorage`（async SQLAlchemy 2.0 + Alembic，驱动由用户选：aiosqlite / asyncpg / aiomysql / asyncmy）。SQL 共 15 张表：credentials、voice_profiles、agents、sessions、sops、sop_runs、schedules、teams、knowledge_bases、knowledge_reindex_batches、knowledge_documents、mcps、skills、channels、messages。
- **消息总线**：`MessageBus` 抽象了队列、日志、发布订阅、锁、注册表、会话事件、inbox、唤醒、后台任务；实现有内存版和 Redis 版。多进程部署必须用 Redis 版。

## 核心概念

| 概念 | 含义 |
|---|---|
| `Msg` + ContentBlock | 消息是块的序列：Text / Thinking / ToolCall / ToolResult / Data（图片、音频等）/ Hint，多模态与工具调用共用一套结构 |
| 挂起而非阻塞 | HITL 的实现方式：等待确认时 `reply_stream` 直接返回，状态留在 `AgentState`，下次调用续跑 |
| 工具组 | 一组工具 + MCP + 技能的集合，可整体激活或停用，由 agent 自己管理 |
| 中间件 | 用 `next_handler` 串联的责任链，只实现需要的钩子即可 |
| 权限模式 | 从 DEFAULT 到 BYPASS 五档，对应"人在旁边"到"无人值守沙箱"；`bypass_immune` 标记的操作在任何模式下都必须当场确认 |
| Workspace | agent 的文件系统与执行环境，也是 MCP、技能、卸载数据的宿主 |

## 项目结构

```
src/agentscope/
├── agent/            # Agent、A2AAgent、配置类（ReActConfig / ContextConfig / InjectionConfig / ModelConfig）
├── message/ event/ state/     # Msg 与内容块、事件、AgentState / Task
├── tool/             # Toolkit、工具组；_builtin（Bash / Edit / Read / Write / Grep / Glob / AskUser / Skill）；_task（计划工具）
├── model/ formatter/ credential/   # 11 家供应商、12 个适配目录与格式化器、凭证；模型卡片 YAML
├── middleware/       # RAG、长期记忆（Agentic Memory / Mem0 / ReMe）、预算、模型路由、steering、追踪、TTS
├── permission/       # 引擎、规则、决策、模式
├── workspace/        # 工作区基类 + 各后端 + 沙箱内 MCP gateway 客户端
├── mcp/ skill/ pipeline/ sop/     # MCP 客户端、技能加载、团队与目标管线、SOP
├── rag/              # 解析器（pdf / word / ppt / excel / 图片）、切块器、5 种向量库
├── realtime/ tts/ asr/ embedding/ classifier/     # 语音与多模态
├── console/ tui/     # 终端调试界面
└── app/              # Agent Service：_router、_service、_manager、storage、message_bus、channel、hub、rag
examples/             # 11 个目录：agent_service、web_ui、pipeline、workspace、rag、long_term_memory、a2a、realtime 等
```

## 技术栈

| 类别 | 技术 |
|---|---|
| 运行时 | Python ≥3.11，全链路 async；setuptools 打包 |
| 核心依赖 | pydantic（消息、状态、事件、配置都是模型）、openai / anthropic / dashscope SDK、`mcp>=2.0.0`、httpx、jinja2、jsonschema、json_repair、tree_sitter（Bash 解析） |
| 服务 | FastAPI、uvicorn、APScheduler、ag-ui-protocol、aiortc、python-socketio |
| 存储 | Redis；async SQLAlchemy 2.0 + Alembic；S3 兼容 blob（aioboto3） |
| 沙箱 | aiodocker、e2b、daytona、opensandbox、kubernetes-asyncio，另有本地 Bubblewrap 与 Apple Container |
| 可观测 | OpenTelemetry API / SDK / OTLP exporter |
| 记忆与 RAG | mem0ai ≥2、reme-ai；pypdf、python-pptx、python-docx、openpyxl |
| Web UI（示例） | React 19、Vite 8、TypeScript 6、TanStack Query 5、react-router 7、Tailwind 4、i18next，pnpm 管理 |
| 工程工具 | pre-commit（black、flake8、pylint、mypy、pyroma）、pytest、pytest-forked、coverage |

## 构建与测试

```bash
# 安装 SDK
uv pip install agentscope            # PyPI 当前 2.0.13
# 源码开发：dev 含 full 全量可选依赖
uv venv && source .venv/bin/activate && pip install -e ".[dev]" && pre-commit install

# 质量检查与测试（与 CI 一致；CI 在 ubuntu / windows / macOS 上跑 Python 3.11）
pre-commit run --all-files
pytest tests                          # CI 实际命令：coverage run -m pytest tests -v

# 启动 agent service 与 Web UI（示例默认连本地 Redis）
cd examples/agent_service && python main.py
cd examples/web_ui && pnpm install && pnpm dev
```

## 设计权衡

1. **单一 `Agent` 类**：1.0 废弃 `DialogAgent` 与 prompt 式 ReAct agent，2.0 只留一个 `Agent`，行为差异交给中间件和配置。代价是 `_agent.py` 单文件 4340 行。
2. **挂起实现 HITL**：等待确认时直接返回而不是阻塞协程，天然适配 HTTP 服务和多进程；代价是续跑协议复杂，调用方必须带回确认或外部结果事件。
3. **模型能力优先于框架约束**：不做固定编排，靠运行时状态注入让模型自己规划，计划就是状态里的任务列表加四个工具。
4. **结构化的上下文压缩**：摘要固定为任务概览、当前状态、重要发现、后续步骤、需保留上下文五段，并要求把相对时间和指代写成绝对形式，因为摘要会被再次摘要。代价是每次压缩多一次模型调用。
5. **工具按属性切批**：`is_concurrency_safe` 决定并发还是顺序，宁可牺牲并行度也不让有副作用的调用交错。
6. **权限默认最严**：DEFAULT 下除只读调用外都要确认；BYPASS 明确不保证安全（`rm -rf /` 也不会拦），无人值守建议用 DONT_ASK（ASK 一律转 DENY）。
7. **调度与执行解耦**：APScheduler 定时器只由一个节点持有，触发后往会话 inbox 写提示并入唤醒队列，由任意进程的 `WakeupDispatcher` 接手；存储是事实源，每 60 秒对账一次。
8. **可选依赖惰性导入**：核心依赖保持小，缺可选包只在用到时报错；代价是用户要自己拼 extras。

## 版本演进与路线

- 2024：arXiv 2402.14034，多 agent 平台（消息传递、分布式中枢）。
- 2025-08：1.0（arXiv 2508.16279），转向"开发者中心"：全异步、tools API、会话与状态、OpenTelemetry 追踪、MCP、长期记忆；暂时移除分布式与 RAG。
- 2026-05：2.0 发布。之后按月追加：团队与 RAG、Mem0（06）；ReMe 与 K8s / OpenSandbox / Daytona 沙箱（07）；Pipeline、渠道、hub、Console（08）；A2A、实时语音、SOP、TeamPipeline、模型路由（09）；WebRTC 语音（10）。
- 路线图：长期目标是"面向 agent 的编程（AOP）"；当前重点是语音 agent（TTS → 多模态 → 实时多模态）、技能集成、A2UI / A2A，以及 Agentic RL（Tinker 后端、按运行历史调优）。
- 原独立的 agentscope-runtime 仓库，其 README 称已被 2.0 原生吸收并将归档为只读（2026-12-18 核验），新项目直接用 2.0。

## 生态与关联

| 周边 | 说明 |
|---|---|
| agentscope-ai/docs | 用户文档独立仓库，功能改动需配套 docs PR |
| agentscope-skill | 官方 skill，2026-09 起支持 v2 |
| AgentScope Studio | 1.0 推出的可视化追踪与调试工具，含内置 copilot Friday |
| 协议 | 工具接入走 [[mcp-protocol]]；跨 agent 通信走 [[a2a-protocol]]，`A2AAgent` 是客户端适配器 |
| 可观测 | OTel 原生，可对接 [[langfuse]]；示例演示导出到 [[mlflow]] |
| 持久化执行 | 挂起与续跑只覆盖单次回复，长程工作流语义弱于 [[temporal]]、[[polos]] |
| 调度 | `SchedulerManager` 只管"何时唤醒 agent"，不是集群作业调度，后者仍需 [[argo-workflows]] 一类工具 |

- 生态全景见 [[ai-agent-ecosystem]]；同类框架对照 [[langchain]]、[[deer-flow]]。
- 沙箱隔离可对照 [[agent-sandbox]]、[[openshell]]。

## 相关链接

- GitHub：https://github.com/agentscope-ai/agentscope
- 文档：https://docs.agentscope.io/
- PyPI：https://pypi.org/project/agentscope/
- 论文：https://arxiv.org/abs/2402.14034（2024）、https://arxiv.org/abs/2508.16279（1.0）
- Roadmap：https://github.com/orgs/agentscope-ai/projects/2
