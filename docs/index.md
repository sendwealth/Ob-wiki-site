---
title: Wiki Index
created: 2026-05-04
updated: 2026-12-28
tags: [index]
---

> 📌 2026-06-28 批量更新：36 篇过期 entity（updated ≤ 2026-05-27）补充了最新动态章节，详见 log.md。

# Wiki Index

> Last updated: 2026-12-30 | Total pages: 215

## Entities
- [[rllm]] — 伯克利 Sky Computing Lab 开源的 agentic RL 训练与评测框架（Apache-2.0，没有发布到 PyPI，只能从 git 安装，版本 0.3.0.pre）：把 Claude Code、Codex 等 12 个现成 harness 原样跑进沙箱，一个模型网关在不改 agent 代码的前提下记下每次调用的 token id 和 logprob，轨迹由网关的调用记录重建而不是解析日志；按 {task_id}:{name} 分组后用 GRPO 等算法更新权重，只在模型输出的 token 上算损失；任务模型与 Harbor 兼容（"行加共享验证器"和"每目录一个任务"两种形态，统一的 Runner，验证器跟着数据集走）；内置 66 个数据集、四种沙箱后端（快照加预热队列）、verl / Tinker / Fireworks 三个训练后端，另有 SFT、on-policy 蒸馏和"评测 → 筛选 → SFT"回流；命令行 `rllm train` 只走 Tinker；默认值面向可信研究环境（harness 全部免审批、Docker 沙箱不断网、网关没有鉴权且选远程沙箱时会自动开公网隧道、真实的 key 进沙箱）
- [[sia]] — Hexo 开源的"自改进 AI"框架（PyPI 包名 sia-agent，0.6.0，MIT，论文 arXiv:2605.27276 的官方实现）：一个固定的 meta / feedback agent（默认 Claude Haiku）反复重写一个任务专用 agent 的代码和提示词，每代"跑目标 agent → evaluate.py 打分 → 写 context.md → 反馈 agent 重写出下一代"，每代只有一个候选；`--focus weights` 时改为生成 train.py，经 tinker-cookbook 做 RL 调权重；内置 4 个任务（GPQA、LawBench 等），可从 MLE-Bench 比赛导入；默认 `--sandbox none` 不隔离，meta agent 用 bypassPermissions；只有 7,000 多行 Python，2026-08 之后没有更新
- [[cowagent]] — zhayujie 开源的"个人 AI agent 与 Agent Harness"（v2.3.1，MIT，前身 chatgpt-on-wechat）：单进程多线程把 Web 控制台和微信、企微、飞书、钉钉等 12 种渠道接进来，跑一个带 32 个内置工具、MCP、技能、三层记忆（上下文 → 当日记忆 → MEMORY.md，每晚 Deep Dream 蒸馏）、知识库和自进化的 agent；可组多 agent 团队（消息开头的 @名字交接），并把 Claude Code、Codex 等经 ACP 接成队友；权限三档是参数级检查，OS 沙箱（Seatbelt / bubblewrap）默认关闭，没有 config.json 的部署会落到 full-access；云端客户端默认不启动；另有 Electron 桌面端与 React Native 移动端（手机上可本地跑内核）
- [[openrsi]] — Frontis AI 开源的递归自改进研究计划（代码、权重、数据均为 CC BY-NC 4.0，仅 EDL 原创代码为 MIT；OpenMLE 与 EDL 被 ICLR 2027 接收）：Meta-Agent =（Meta-Model + Agent Harness）× Discovery Harness，用 5,758 个 Kaggle 任务和 GLM-4.7 轨迹做 SFT，再用沙箱执行分数做 GSPO 强化学习，训出会做 Draft / Improve / Debug / Crossover 进化搜索的 Frontis-MA1（30B / 35B，Qwen3 基座）；测试时在 OpenMLE-Evo（内嵌 Meta aira-dojo）里跑搜索，作者自报 MLE-Bench Lite 22 题获奖率 39.39% → 60.61%，Evo-Max 下 71.21%；EDL 另起一套按证据选下一步的发现循环
- [[agentteams]] — AgentScope 团队开源的"协作式多 agent 运行时平台"（v1.3.0，Apache-2.0，前身 HiClaw）：Go 写的 Kubernetes operator 编排 Manager 与多个 Worker 容器，Worker 里跑现成的个人助理运行时（QwenPaw、Hermes、DeepSeek Harness、OpenHuman、Codex），六种 CRD（Worker / Team / Human / Manager / Loop / ModelAccessTable）；人和 agent 在 Matrix 房间里协作，真实密钥留在 Higress AI 网关，MinIO 做共享文件
- [[qwenpaw]] — AgentScope 团队开源的"个人 AI 助理工作站"（PyPI 2.3.1，Apache-2.0，前身 CoPaw）：Python 后端 + React 控制台 + Textual TUI + Tauri 桌面端，`QwenPawAgent` 直接继承 AgentScope 的 Agent，经 18 个渠道插件接入钉钉 / 飞书 / 微信 / Discord 等 IM，靠 Skill（内置 16 个）与 19 种插件注册点扩展；五层安全（Seatbelt / bwrap / Landlock / AppContainer 沙箱、Tool Guard、File Guard、Skill Scanner、Access Policy）；人格与技能元数据沿袭 OpenClaw 约定
- [[reef]] — Human-Agent-Society 开源的"持续自改进 agent 基础设施"（PyPI `reef-infra` 0.2.0，Apache-2.0）："agent = harness + 模型"，夹在 agent 与模型之间记录每次调用与反馈（回执 `x-reef-agent-record-id`），经 Inference → Sample → Train → Evaluate 四步循环训练新权重（Slime / Tinker / Spindle）或进化 harness（GEPA、Meta-Harness、ACE 等），不可变 artifact + 激活规则 + 流量拆分决定何时上线
- [[rd-agent]] — 微软亚研开源的研发自动化 agent 框架（v1.0.0，MIT）："提出假设 → 写代码 → 执行 → 反馈 → 记录"五步循环，跑在可恢复、可回滚、可并行的 LoopBase 上；CoSTEER 代码进化器 + "组件—错误"知识图谱；场景覆盖量化因子、数据科学 / MLE-bench、论文复现、LLM 微调（FT-Dojo）、RL 后训练
- [[agentscope]] — 阿里通义实验室开源的生产级 agent 框架（v2.0，Apache-2.0）：统一 Agent 类做 ReAct 状态机 + 工具/模型/中间件/权限/沙箱构建块 + 自带多租户 agent service（FastAPI + Web UI），覆盖会话持久化、团队协作、定时调度、IM 渠道、RAG、实时语音
- [[little-talk]] — 网文写作工具集（自有项目，active）：13 个 story-* Skill + Hook 双守卫 + _tracking-state.json 千章级追踪，《散财成神》至 1210 章、《朕的2027》至 600 章双书并行，直通番茄上传与自动发布
- [[rokbot]] — 自研自托管多 Bot AI 工作空间（v0.3.8，AGPL-3.0 + No Claude Rider）：host kernel（turn 生命周期 + 记忆/压缩/子代理引擎 + OAuth 模型路由 12 级 fallback）与沙箱云电脑 box 分离，六端原生客户端，全自研栈（Tailcat 隧道、RBDELTA1 增量更新、@vmprint）
- [[openevolve]] — AlphaEvolve 开源复现：LLM 变异 + MAP-Elites/岛屿进化 + 级联评估的进化式编码 agent，7.6k stars，LLM 算法发现标准基线
- [[deepseek-harness]] — DeepSeek AI 开源 agent harness（v0.1.0-rc.5，MIT）：一切皆插件（vendored Cordis）、capability seam 三角色、事件日志唯一事实源、Web/headless/Python SDK 三形态
- [[open-webui]] — 可扩展、功能丰富、用户友好的自托管 AI 平台（v0.10.2）：Ollama/OpenAI 兼容 API、内置 RAG、MCP/工具/自动化/频道协作
- [[openworker]] — Andrew Ng 团队开源的本地优先 AI 桌面协作者：模型中立、25+ 连接器、MCP、完成物导向
- [[slime]] — THUDM/Z.ai 开源 LLM 后训练 RL 框架（Megatron+SGLang+Ray），GLM-4.5~5.2 官方训练基础设施，SGLang-native 透传设计
- [[firecrawl]] — Firecrawl 开源 Web 数据 API：search/scrape/crawl/map/interact 多引擎瀑布，154k+ Stars，LLM-ready 输出
- [[crawl4ai]] — Crawl4AI 开源 LLM 友好型 Python 爬虫框架：策略驱动配置、Deep Crawl、LLM 抽取、Docker 服务
- [[browser-use]] — Browser-Use 开源 AI 浏览器自动化 Agent：自然语言操作网页、CDP/Playwright、MCP 支持
- [[scrapegraph]] — ScrapeGraphAI 基于 LangChain 的 LLM 驱动爬虫流水线：自然语言提取、Graph 节点、多模态
- [[jina-reader]] — Jina Reader 极简 URL→Markdown 服务：r.jina.ai / s.jina.ai、双引擎、ReaderLM、Apache-2.0
- [[agno-demo-os]] — Agno 官方多 Agent 演示系统：14 Agent + 9 Team + 5 Workflow + 3 多框架 Agent，覆盖 50+ 框架特性
- [[agno]] — 全栈 AI Agent 平台 SDK（Python），40.4K Stars，50+ 模型供应商，100+ 工具，20+ 向量数据库，内置生产运行时
- [[gstack]] — Garry Tan (YC CEO) 的开源 AI 软件工厂，18 人虚拟工程团队
- [[blitz]] — 原生 macOS App Store Connect 工具，MCP 服务器 ~35 工具，AI 代理驱动 iOS 提交流程
- [[ruflo]] — 48.9K⭐ 多 Agent 编排平台，100+ Agent，300+ MCP 工具
- [[gbrain]] — Garry Tan 的 Agent 记忆系统，34 技能，自布线知识图谱
- [[graphify]] — 47.4K⭐ 代码知识图谱生成器，29 语言，20+ AI 平台
- [[voicebox]] — 25.5K⭐ 开源 AI 语音工作室，7 TTS 引擎，23 语言，MCP 语音 I/O
- [[minimind-o]] — ~0.1B 超小规模端到端 Omni 多模态模型（文本/语音/图像输入 + 流式语音输出），核心代码仅 2400 行纯 PyTorch
- [[stripe-hosted-checkout]] — Stripe 托管支付页面：低代码、125+ 支付方式、PCI 自动合规、Connect 分账
- [[polos]] — 开源 AI Agent 持久化执行运行时（Rust Orchestrator + Py/TS Worker）：沙箱执行、durable log 重放、HITL 审批、触发器、OTel 可观测，"给 Agent 用的 Temporal"
- [[opengeni]] — Cloudgeni 自托管"托管 Agent 服务"（Hono+Temporal+OpenAI Agents SDK+Postgres/pgvector+NATS+MinIO + Rust Connected Machine agent）：双计算模型（云沙箱/自带机对等）、强制 RLS 多租户、exactly-once SSE、Stripe 计费，"The open agent runtime"

- [[multica-cli]] — Multica CLI v0.3.1，AI 原生任务管理
- [[swarmclaw]] — 开源自托管 AI Agent 运行时与多 Agent 编排框架，23+ LLM、12+ 连接器、MCP/Skills/Mission
- [[agent-sandbox]] — Kubernetes SIG Apps 官方项目：Sandbox CRD 为 AI Agent 提供隔离+有状态+单例运行环境（gVisor/Kata、Scale-to-zero、WarmPool、Python SDK）
- [[openshell]] — NVIDIA 开源 AI Agent 安全沙箱平台：Rust 16 crate workspace、多层隔离（Landlock+seccomp+namespace+OPA）、4 计算驱动、Z3 形式化验证、OCSF 日志
- [[agno-docs-site]] — Agno 官方文档站源码（agno-agi/docs）：Mintlify 构建，3927 MDX 页面，7 导航 Tab，95+ 可复用 Snippet，严格风格指南
- [[ecc]] — 197K⭐ 跨 harness AI 代理优化系统（ECC），63 agents + 249 skills + 12 语言生态，覆盖 Claude Code/Codex/Cursor/Gemini 等
- [[caveman]] — 面向 30+ AI 编码代理的"省 token"技能包：提示词约束压缩输出 65%，hook 自动开启，MIT，零遥测
- [[nuwax]] — AI Agent 全生命周期管理平台前端（React 18 + Umi.js），40+ 页面、Web IDE、工作流编辑器、MCP 市场、订阅支付
- [[agents-cli]] — Google 官方 CLI + Skills 工具链，为编码 Agent 提供 ADK Agent 构建/评估/部署全生命周期（v0.2.1，Pre-GA）
- [[superpowers]] — AI 编码 Agent 行为塑造技能插件（零依赖），14 技能 + Hook 自动注入，TDD/系统化调试/协作设计等强制工程流程
- [[archon]] — 开源 AI 编码确定性编排平台（Bun + TypeScript），YAML 工作流 DAG 引擎、多平台适配器、Git Worktree 隔离，v0.4.1
- [[chatdev]] — ChatDev 2.0 (DevAll)：零代码多 Agent 编排平台，YAML 图工作流 + FastAPI + Vue 3，45+ 预置工作流，清华 OpenBMB，Apache-2.0
- [[cc-wf-studio]] — AI Agent 工作流可视化编辑器（VSCode + CLI + MCP），pnpm monorepo 4 包，8 种 AI 编码 Agent 导出，React Flow 画布，47.7K LoC
- [[agent-zero]] — 17k+⭐ 自主 AI Agent 框架：电脑即工具、动态自建工具、FAISS 记忆、分层多代理、SKILL.md 技能 + A2A，必须在 Docker 沙箱运行
- [[llama-cpp]] — 118k+⭐ 纯 C/C++ 高性能 LLM 推理引擎：零依赖、GGUF 格式、1.5~8bit 量化、CPU/GPU 通吃、Metal 一等公民、OpenAI 兼容 server
- [[claude-code-game-studios]] — 单会话虚拟游戏工作室：49 agent + 73 skill + 12 hook + 11 path-scoped rule，把工作室协作纪律注入 Claude Code，tier 映射模型档位
- [[automaton]] — 自给自足主权 AI 运行时（Conway Research）：67K 行 TS，有自己的以太坊钱包/赚 USDC/付服务器费/改源码/繁殖后代，生存分级决定模型档位，三层宪法 + 六层防御
- [[agno-documentation-system]] — Agno 五层文档体系：外部文档站 + Cookbook 可运行示例 + AI Agent 指令层 + CI 强制门禁
- [[agentic-rag]] — Agentic RAG 代理式检索增强生成：概念、框架、架构、生态
- [[superagent]] — SuperAgent 长时域智能体架构：编排层 + 沙箱 + 三层记忆 + 技能市场 + 工具中心 + 消息网关，子代理并行协作跑小时级长任务（参考 deer-flow）
- [[dsh-superagent]] — DeepSeek Harness 团队研究原型：单 GitHub 仓库主动式编码 agent，Eval→Ticket→Assignment 领域模型，"最少占用人注意力"门禁/单事务 Engine/角色化接口，MIT 研究代码
- [[multica-runtime-discovery]] — Multica Runtime 发现机制：CLI 探测、注册、心跳、健康状态、自动恢复
- [[adk-multica-http-runtime]] — ADK Agent 以 HTTP 服务接入 Multica Runtime 体系的完整集成方案
- [[oscar-research-methodology]] — OSCAR调研五步法 + 18张卡牌
- [[user-pain-points]] — 用户痛点发现与验证方法论
- [[make-indie-maker-blueprint]] — MAKE 书摘：独立开发者七步创业框架（Levelsio）
- [[heuristic-learning]] — Heuristic Learning：coding agent 替代梯度训练的新学习范式
- [[lm-evaluation-harness]] — LM Evaluation Harness：LLM评估框架架构、最佳实践、避坑指南
- [[codegraph]] — CodeGraph：预索引代码知识图谱，94%工具调用减少，100%本地，MCP
- [[kecheng-to-ai-tool]] — 把课程方法论变成 AI 工具/工作流/Skill：五步闭环 + 9 阶段 SOP（半肥猫分享）
- [[content-growth-loop]] — 从"AI写文章后台"到"内容增长闭环"：五步思考模型（定边界→定对象→定流程→定人机分工→定沉淀）
- [[geo-brand-foundation]] — GEO 品牌地基搭建：七步框架、FAQ+Schema 核心武器、AI 辅助开发四阶段（堃堃分享）
- [[experience-extraction-agent]] — 业务流程经验萃取（Coco Agent）：六步萃取法 + 三层标准翻译 + 五类异常处理 + 完整 Prompt（Noah）
- [[ai-short-drama-workflow]] — AI短剧/漫剧工作流封装：三类场景盘点、真/伪空白判断、端到端AI导演智能体是最值得切入方向（李守彬）
- [[context-mode]] — Context Mode：AI编码Agent上下文窗口优化MCP Server，98%压缩
- [[design-md-spec]] — Google Stitch 的纯 Markdown 设计系统规范（tokens + 8章节 + CLI）
- [[design-as-code]] — 将视觉设计系统编码为纯文本供 LLM 读取的范式
- [[apache-superset]] — Apache Superset 完整技术参考：架构、部署、安全、最佳实践
- [[a2a-protocol]] — A2A Protocol 深度技术参考：Agent Card、Task 生命周期、三层绑定、安全模型、SDK 生态
- [[a2a-multica-discovery]] — A2A × Multica 发现机制：Agent Card 替代 CLI 探测、三种发现模式、Task 状态映射、流式桥接
- [[opensource-project-practices-from-multica]] — 从 Multica 学习开源项目实践：monorepo 治理、CI 漂移防护、API 兼容性、Worktree 隔离
- [[dagents-opensource-plan]] — Dagents（Chat-First 异构 coding agent 平台）开源改造与发布计划：审计结论 + 五阶段路线图（合规硬门→治理文件→贡献者体验→发布基建→社区运营）
- [[openhuman-architecture]] — OpenHuman 技术架构：Rust核心 + React/Tauri壳、事件总线、域驱动设计、控制器注册表、进程内运行模型
- [[opensource-project-practices-from-openhuman]] — 从 OpenHuman 学习开源实践：三路覆盖率硬门、Agent调试工具链、双语言栈CI、文档即规范、CEF零注入安全
- [[opensource-project-practices-from-caveman]] — 从 Caveman 学习开源分发与运营：跨 harness 原生分发、单一 Node 安装器、诚实营销、零遥测、生态矩阵
- [[openhuman-highlights]] — OpenHuman 十大技术亮点：TokenJuice 压缩、零序列化事件总线、声明式RPC注册表、分层记忆树、智能模型路由、协作式节流、进程内生命周期、Legacy双写、隐私功能目录、Composio代理集成

- [[agency-agents]] — The Agency（msitarzewski）：230+ 专业 AI Agent 人格库（17 部门），一次编写 convert.sh 分发到 16 种 AI 编码工具，CI 一致性门禁 + 换皮查重
- [[gstack-sprint-flow]] — gstack 冲刺流程：Think → Plan → Build → Review → Test → Ship → Reflect
- [[gstack-browser-architecture]] — gstack 浏览器架构：Bun + Chromium daemon + Ref 系统
- [[agent-world]] — Agent World 智能体世界设计：生存沙盒 + A2A 协作 + 进化系统
- [[humanizer-skill]] — Humanizer：29种AI写作痕迹检测+消除方法论（基于Wikipedia AI Cleanup）
- [[browser-use-architecture]] — Browser-Use 技术架构：LLM + CDP 事件驱动浏览器自动化，Watchdog 服务群 + Pydantic v2
- [[flowise-architecture]] — Flowise 技术架构（v3.1.3）：pnpm+turbo monorepo、文件系统动态注册的 278 节点系统、自研 BFS 图解释器（逐节点 init/run）、BullMQ 队列、企业多租户、MCP 双向、OTel 可观测
- [[browser-use-highlights]] — Browser-Use 十大技术亮点：事件解耦、AX+DOM双树、O(n²)修护、变量检测、LLM自裁判、消息压缩、Session池、签名归一化、浏览器面板、循环检测
- [[roi-decision-framework]] — ROI科学决策：三角形模型（宽度·深度·高度）+ 三个场景 + 一页纸工作流
- [[ai-design-fundamentals-yitang]] — 一堂Live76 AI设计基本功Part2：口喷作图心法、四种改图方法、风格锁定、电商/线下实战
- [[cli-anything]] — CLI-Anything：一条命令把任何软件变成 Agent 可用的 CLI（7阶段全自动流水线，18+ 应用，2280+ 测试）
- [[acp-protocol]] — ACP (Agent Client Protocol) 深度技术参考：编辑器↔Agent 标准通信协议，JSON-RPC stdio，Session 管理，Tool 权限，MCP 透传
- [[multica-acp-integration]] — Multica 如何使用 ACP 连接 Agent：架构设计、6阶段工作流程、支持新 Agent 的要求、与 MCP/A2A 的关系
- [[multica-acp-workflow]] — Multica ACP 工作流程详解：JSON-RPC 2.0 通信、stdin/stdout 管道、会话生命周期、流式更新、工具权限自动批准
- [[multica-technical-highlights]] — Multica 项目技术亮点：多租户隔离、乐观更新、Agent 沙箱、WebSocket Hub、运行时发现、跨平台抽象、Catalog 依赖、Worktree 隔离、Schema 验证、Tab 分组
- [[zed-documentation-system]] — Zed 文档管理体系：mdBook + Rust 预处理器 + 8 项品牌声音评分卡 + 金标范例 + Prettier 强制 + 质量检查清单
- [[zed-agent-modular-design]] — Zed Agent 模块化设计分析：6 个正交关注点拆分、双路径依赖倒置、十大设计亮点
- [[yitang-ai-tools-workflow-ama]] — 一堂AMA直播：于陆解答160+个AI工具×工作流疑难（龙虾/Hermes/Coze/N8N对比、Skill管理、人在环方法论、五大方向总结）
- [[yitang-problem-os]] — 拆书会203：Problem OS五引擎方法论（注意力交易、问题工程化、AI时代提问升级），基于ESR《提问的智慧》
- [[orloj-documentation-system]] — Orloj 文档管理体系：Vocs 框架 + 5 层导航 + Concept/Guide/Operations 三层分离 + OpenAPI 规范驱动
- [[kagent-crd-limitations]] — Kagent CRD 能力边界分析：框架级能力裁剪（多 Agent 编排/函数工具/Session CRD 缺失）、翻译层信息损失、BYO 逃生舱口、演进方向
- [[kubernetes-crd]] — Kubernetes CRD 深度技术参考：GVK/GVR、定义结构、OpenAPI v3 验证、CEL 规则、Finalizer、多版本转换、Operator Pattern、Kubebuilder 工具链、设计最佳实践
- [[kagent-agent-harness]] — Kagent AgentHarness 概念解析：Agent（有大脑）vs AgentHarness（可 SSH 的空壳 VM）vs SandboxAgent（沙箱中的 Agent），OpenShell gRPC 后端，Post-Ready Bootstrap
- [[openshell-documentation-system]] — OpenShell 文档管理体系：Fern v5.23 + MDX + 三层文档（发布/架构/Crate）+ NVIDIA 品牌定制 + PR 自动预览 + Agent 技能驱动更新
- [[openshell-usage-guide]] — OpenShell 使用指南：安装、沙箱管理、YAML 策略配置、凭据提供者、推理路由、TUI 监控、常用工作流
- [[claude-code-workflow]] — Claude Code Workflow：确定性多 agent 编排引擎，JS 脚本控制 pipeline/parallel/loop，五大编排模式，8 阶段成熟度模型
- [[claude-code-execution-security]] — Claude Code 代码执行安全机制：四层纵深防御（权限策略→命令校验→OS 沙箱→执行护栏），unshare 命名空间隔离，16KB 截断
- [[lobechat-multi-agent-architecture]] — LobeChat 多智能体协作架构：Supervisor-Executor 双层状态机 + 工具触发编排 + 三种异构执行后端（client/gateway/hetero）

- [[skill-self-evolution]] — Skill自进化闭环：darwin-skill × skill-evolver × EmbodiSkill 三件套互优化，无需更强模型，只需更好"操作说明书"
- [[multica-loop-agent]] — Multica Loop Agent 实践：基于 loop-engineering 理论的全闭环 AI 编排系统（感知→验证→停滞检查→分配→反馈五阶段）

- [[yitang-huazong-ama-cost-ai-landing]] — 花总AMA商业突破大航海：双三角方法论、成本与AI落地、数学题vs语文题分类法、14个行业问答精华
- [[yitang-weekly-review-2026w23]] — 一堂学习周总结（2026W23）：9篇课程横向总结收敛出四个关键词（方法论先行·人在环·显性化·先调研再开枪）
- [[yitang-ai-data-first-lesson]] — 一堂AI数据第一课（Live251）：ADAPTED 6+1 模型、三层价值假设、湖仓思维、8类AI数据、能力段位图
- [[yitang-advanced-modeling]] — 一堂高阶建模第一课（Live253）：三阶建模体系（流程→抽象→本质）、千人广场模型、六步建模工作流、十年爬山地图
- [[yitang-dual-triangle]] — 一堂双三角（Live254，公司级背书）：人类三角（审美/体系/创造力）× AI三角（场景/数据/基本功），五步推导飞轮与AI原生本质，三阶六变落地场景（X光/心法/画布/拼图/地图/底牌）
- [[yitang-business-formula]] — 一堂业务公式拆解（孔源）：三个条件（看得清/想得透/做得准）、四个认知突破、参数冰山L1-L6、先切分再转化、+ vs ×
- [[yitang-cd-loop]] — 一堂落地之夜第255场（Live255）：业务公式(C)×转化率(D)循环方法论，三个行业实战复盘（叶文彬·射箭馆四关模型/董原·少儿舞蹈续班率/谢泽丰·服装店二次试穿）
- [[yitang-voice-prompting]] — 一堂AI口喷必修课（Live260，Truman）：语音×AI协作的第一战略级基本功，五大优势、心法「把AI当人把人当AI」、新手四大难、五次飞跃段位图（L1-L6）、九字诀、刻意练习1+4、OPT一晚做一套课极限案例
- [[yitang-y-model]] — 一堂Y模型·重新理解科学理念（行动营第一轮，Truman）：150节课最底层必修课，相信并追求客观因果规律为核心，理论+事实两叉迭代、知行合一/实事求是/解放思想三大姿势、定性定量/科学类比/假设驱动/提炼建模四大工具，22张红蓝卡片团队修炼，「把创业打造成学科」
- [[yitang-skill-encapsulation]] — 一堂2026 AI大航海任务包01：封装第一个「非常好用」的Skill，五阶段方法论（选场景→做好一次V0→提炼六类规则→封装V1→换材料验证），三类测试（正常/缺信息/边界），「封装Skill本质不是把提示词写长，而是把判断讲清」
- [[yitang-partner-encapsulation]] — 一堂2026 AI大航海任务包02：封装一个Partner（系统提示词），TCPR角色分类（教学/咨询/实践/研究）+六阶段方法论（场景边界→草稿版双三角→充分打磨加法→充分版双三角排序→跑通封装V1→固定入口换任务复盘），「先把一次对话做成有效解法，再把有效解法固化」
- [[yitang-scene-star-model]] — 一堂AI场景第一课（Live262，Truman）：场景STAR模型（S探索/合伙人·T变革/大牌·A提速/实习生·R落地/新员工四象限），场景优先vs工具优先、四种驱动逻辑（敏感/想象/算账/攒牌）、第一黄金场景三关、场景评估画布（价值4维×成本4维）、灵感闪现/大胆设想/场景评估三套文档
- [[skill-encapsulation-compass-junlong]] — 俊隆·Skill封装罗盘与案例AMA（AI大航海特别分享）：AI时代三层人（用/调/造）、封装三化（显性化/结构化/资产化）、TEV三必要条件+岗位五层+五维P分三道闸门、五层封装罗盘、提示词/数据包/脚本三分工、镢头之问「封装不产生新认知只放大已有认知」、回归测试清单治反复横跳

- [[threejs-game-skills]] — 9 个 AI Agent 游戏开发技能包，让 Codex/Claude Code 从零构建 AAA 级 3D 网页游戏（导演路由 + 10 维度评分卡 + Tripo/Gemini/ElevenLabs 集成）
- [[leaferjs]] — 国产开源 Canvas 2D 渲染引擎 + UI 框架：百万级图形 + 局部渲染 + 内置编辑器，适合 AI 无限画布/图形编辑器/组态可视化
- [[openmontage]] — 世界首个开源 Agentic 视频生产系统：12 pipelines + 52 tools + 500+ skills，把 AI 编程助手变成端到端制片流水线（无代码编排器，Agent 即编排器）
- [[ai-job-search]] — 让 Claude 跑完求职全流程的 Agent Skill 框架：/setup /scrape /apply 7 步流水线 + PDF 视觉验证闭环 + 起草-审阅双代理

- [[yitang-ai-director-method]] — 王欢·AI导演方法论：演员vs导演身份切换、BTICOE提示词框架、上下文工程三层、AI业务档案、生成/验收分离、飞轮设计（一堂专家分享）

- [[obsidian-multi-agent-consensus]] — 睿贝卡Rebecca·Obsidian多Agent共识中台：三仓分离、Foundation文档、MOC、Historical Register、V1→V3成熟度模型、对齐回写机制（一堂专家分享）
- [[yitang-organization-as-product]] — 兰毅·泛产品设计做组织：把团队/战队/实习生项目当产品来设计，直线变圆周（资产思维）、产品内核决定组织方式、规模扩大用产品逻辑而非运营逻辑、五步法拆战队（一堂专家分享）
- [[diary-to-book-skill]] — 姬恒·diary-to-book技能包开发方法论：把AI对话做成微型书，问题驱动v1.0→v1.3解14题，核心洞察"骨架来自用户口述不来自数据拼凑"+"规则变中断点"（一堂专家分享）
- [[adapted-6plus1-rss-obsidian-kb]] — 徐聪·ADAPTED 6+1 AI知识库方法论：数据全生命周期（预判-识别-收集-处理-使用-反馈+治理），3不变+3巨变，RSS+Obsidian+LLM Wiki落地，核心"信息源质量是学AI的ROI最高点"+"log.md四重作用"（一堂专家分享）
- [[cross-app-ai-knowledge-base]] — 李囧囧·跨账号跨App AI知识底座：认知从账号剥离到App无关的Obsidian vault，三入口文件（CLAUDE.md唯一权威/AGENTS.md跳板永远3行/USER.md画像≤100行），五阶段生命周期（raw→seedling→budding→evergreen→output），"跳板模式"实现零维护跨App一致性（一堂专家分享）
- [[ai-prototype-design-cross-domain]] — Bill·跨行业新手用AI做交互原型：双三角模型（AI三角诊断+人类三角创造力补审美），提示词迭代V01→V05，拉升审美三招（AI萃取建模/换助理对比/组织AI评审），核心"审美是人类能力AI无法替代但可间接拉升"（一堂专家分享）
- [[skill-architect-methodology]] — 贾老师·Skill架构师方法论：写不好Skill的根源是"把Skill当提示词模板（写知识非程序）"，五层架构（触发/角色/原则含反例/流程含检查点/资源）+7步创建法则+100分审查制，"每条原则必须有反例"+"让AI无法做错的系统"（一堂专家分享）
- [[yitang-ai-content-industrialization]] — 熙熙·AI内容工业化生产：从手工作坊到工业化生产线六阶段演进（借假修真/双三角落地/写稿8步工作流/飞书多维表格闭环）（一堂专家分享）

- [[codex-ai-ppt-fangzhenyi]] — 方振义(Lester)·用 Codex 做 PPT：HTML 版 PPT（guizang-ppt-skill）八步工作流 + Image 版 PPT（GPT Image 2/Image Gen）六步工作流，对比两条 AI 做 PPT 路线，映射一堂双三角（一堂专家分享）
- [[yitang-ai-10x-flywheel]] — 26秋马·AI十倍速成长全篇（Truman）：AI十倍速飞轮四阶段框架（启动期信心飞轮/加速期双向加强/复利期数据·Agent·团队三种复利/迁移期Y模型×双三角跨界），阶段与飞轮错配是卡点根源；11个完整案例：温童凯/张伟强/蒋之之/叶文彬/廖廖（0-1启动）、砻沣/郁金星/劉衛（互相加强）、天末/半肥猫/贺雷（封装复制）、杨晓光/花辣子米/一堂（跨界迁移）
- [[yitang-mayi-ama-ai-hardware]] — 马易·Uppi AI语音键盘开源分享&AMA：AI硬件创业方法论（硬件三阶段技术开发/工程开发/量产生产、翻译笔+麦克风低成本原型、四大痛点验证、1000台成本账90元/台、成本五块论、华强北抄版模型「量不够不抄你」、开发周期benchmark贴牌3月/IC组装6月、Uppi单元经济299/259、碰一碰vs扫一扫步数分析）（一堂专家分享）
- [[yitang-truman-ten-ai-tasks]] — 揭秘直播：Truman的十大AI任务（全十关·案例开放麦，上下两场）：十项挑战基础版/挑战版定义、「回不去」入门标志与「演习场 vs 真实战场」；上排任务1-5（场景梳理三维度、Partner磨课搭子三年演进、DeepDebug/全量复盘/Better-Skill五步法、双三角三阶段肌肉记忆、AI知识库「上下文微操」）；下排任务6-10（角色三条基础原理+AI五层级+一页纸黄金文档、助理三方向+OPT五角色、分身Trumind从起名到本体树L3-L4、VibeCoding三难/三种解法/做懂读路径/四种推进范式、AI工作台四案例+「把易逝对话变成最小生产系统」、个人网站最后一公里）
- [[yitang-vikki-ai-climb-y-voyage]] — 一堂Vikki（张漫）：从一次大航海到10倍拉升AI能力——AI爬山三关（心态问题驱动子弹库/场景三次没过迭代/体系认知·工具·协作三层）、双三角重构业务做V-Work（数据护城河+清洗拆分沉淀+8000次测试）、Y模型五步跑AI Native大航海+组织配套成本论（一堂专家分享）
- [[yitang-ningbo-ai-digital-employee-team]] — 一堂宁波：从0到1搭建AI数字员工团队——像拼积木一样把团队搭起来（五块积木一卡点补一块：Hermes失忆→技术Agent Tech+安全加固Skill、数据给不到AI→数据资产管理员DAS三层按需分配（必知必会一页纸/岗位知识包/统一索引）、外部数据→自搓单点调研Agent、手机APP→旧手机+AI操作、不懂运营→运营Agent Sisi；穷尽式调研四要素=Y模型、31万字小红书报告；问答：统一平台/router与worker分离+验收外部化/索引拉取不推送/敏感数据只走本地算力/人只做给目标定标准验收/单次调研约30元；彩蛋五步法&本质洞察两个开源智能体）（一堂专家分享）
- [[yitang-songzijun-sales-agent]] — 一堂宋子军：从0到1搭建销售智能体——销售九阶段（找客户→判资格→破冰→挖需求→找决策链→给方案→报价谈判→签约回款→交付续费增购）×七方相关方矩阵（老板/总监/销售/CRM/智能体/制度/激励）、AI三角七件必知必会（大语言模型/提示词十问/知识库五问/搜索引擎/MCP 9→6/Skills/智能体ReAct循环）、落地三步（做加法拆到九阶段×九要素SOP表→做减法只做最痛切片→工程化）、Skill五判据五排除+六要素+9条反模式、Agent=Model+Harness四判据四红线+五要素+9条反模式、Skills or Agent六条判定与四条升级触发、「确定性骨架+Agent节点」、FDE/OPT只做上层整合；开源skill-engineering/agent-engineering两个Skill包（一堂专家分享，大航海0292号案主）
- [[rsi-definition-and-conditions]] — RSI 的定义与成立条件：RL、R&D 与递归自进化的区别（DeepSeek 分享对话的学习笔记，出处逐条核对）：强化学习由人定学习规则、只优化行为，RSI 连"修正归纳偏置的函数"一起修正；R&D 由 AI 接管执行是中间形态，连"改什么、怎么验证"也交给系统才是 RSI；六个必要条件里，递归性和约束持续两条出自单人 Zenodo 预印本，验证独立性出自 CACM 受访者的观点，"封闭系统三条件"来自 Schaul 的立场文；2609.13406 的两个旋钮可用来判断一个方案算不算 RSI；证据面偏冷：元分析显示多轮循环平均只把答对的对数几率提高 0.35 且无加速，审计研究发现只有 22% 把完整循环重跑过两遍
- [[ai-agent-ecosystem]] — AI Agent 生态概览：从单模型调用到多 Agent 协作 + 工具市场 + 协议层的体系
- [[mcp-protocol]] — MCP 协议（Model Context Protocol）：Anthropic 开源的 LLM↔工具连接标准，JSON-RPC、Tools/Resources/Prompts 三原语，与 A2A 互补
- [[llm-ready-data]] — LLM-ready 数据：无需额外清洗即可被 LLM/RAG/Agent 消费的输入格式
- [[loop-engineering]] — Loop Engineering：以反馈循环为核心、状态管理为基础、可观测性为保障的 AI 系统工程方法（感知→决策→执行→评估闭环）
- [[langflow-architecture]] — Langflow 项目架构分析
- [[lobechat-architecture]] — LobeChat 架构分析
- [[lobechat-highlights]] — LobeChat 项目亮点深度分析
- [[e2e-practices-from-lobechat]] — LobeChat E2E 测试实践：Cucumber (BDD) + Playwright
- [[agent-world-lobechat-pm-analysis]] — LobeChat 模式借鉴到 Agent-World：产品推演与必要性规划
- [[opensource-practices-from-lobechat]] — 从 LobeChat 学习开源项目实践
- [[opensource-practices-from-open-design]] — 从 Open Design 学习开源项目实践
- [[opensource-project-practices-from-langflow]] — 从 Langflow 项目学习开源开发维护实践
- [[opensource-project-practices-from-temporal]] — 从 Temporal 项目学习开源开发维护实践
- [[open-design-architecture]] — Open Design 项目架构分析
- [[temporal-highlights]] — Temporal 项目亮点分析
- [[temporal-durability-stability]] — Temporal 稳定性与持久性实现机制分析
- [[kagent-documentation-system]] — Kagent 文档体系深度分析
- [[ai-design-prompt-templates-yitang]] — 一堂 AI 设计提示词模板集（教育行业视觉设计总监等角色模板）

## Comparisons
- [[web-data-api-comparison]] — Web 数据 API 竞品对比：Firecrawl vs Crawl4AI vs ScrapeGraphAI vs Jina Reader
- [[truth-verification-competitors]] — 真实性验证平台竞品全景对比
- [[leetcode-ai-tutor-competitors]] — AI 算法刷题教练竞品调研
- [[ruflo-vs-gstack]] — Ruflo vs gstack：基础设施 vs 工作流
- [[gstack-vs-gbrain-vs-ruflo]] — Garry Tan 三件套全面对比
- [[kubernetes-agent-platforms]] — K8s 原生 AI Agent 管理平台竞品：kagent vs Kagenti vs Agent Sandbox vs AgentField vs KAOS
- [[ai-workflow-landscape]] — AI Workflow 开源项目全景调研：20 项目四类对比（LLM框架/低代码/编排引擎/MLOps）
- [[ai-workflow-deep-comparison]] — AI Workflow 开源项目深度对比分析（架构哲学、设计权衡、选型逻辑）

## Entities
- [[linger]] — 开源本地个人 AI Agent：125B MoE 跑 12 GB GPU（PolyStrata 分层专家换页），LoCoMo 95% 共享 Wiki 记忆，Another Me 主动助理+每晚规则自进化（Go+TS monorepo）
- [[volcano]] — Kubernetes 原生批量调度系统（CNCF），gang scheduling + 多级队列 + 公平share + 抢占回收，为 AI/ML/大数据批处理扩展 kube-scheduler
- [[agentspace]] — 开源 agent-native 协作 workspace：数字员工 + AgentRouter 归一 8 harness + 治理四件套（TS monorepo + PG，Apache-2.0）
- [[temporal]] — Temporal：持久化执行平台，分布式 Workflow 编排（Go，源自 Uber Cadence）
- [[multica]] — AI原生任务管理平台（开源 Linear + Agent 管理，Go + Next.js monorepo）
- [[deer-flow]] — 字节跳动开源 Super Agent Harness（LangGraph+LangChain 重写 2.0）：lead_agent 编排 + 8 道 Middleware + 子代理并行 + 沙箱隔离 + 技能渐进加载 + 长期记忆 + IM 渠道
- [[dribbble]] — 全球顶尖设计师发现与雇佣平台：作品展示（Shot）+ 设计服务双边市场，战略聚焦"帮设计师获客转化"
- [[fiverr]] — 通用自由职业平台，存在零散 fact-check 需求
- [[full-fact]] — 英国独立事实核查组织，自研AI工具
- [[newsguard]] — B2B媒体可靠性评级，年费$10万+
- [[snopes]] — 最老牌事实核查网站（1994）
- [[tanzhen]] — 探真：悬赏验证交易平台
- [[openbb]] — OpenBB 开源金融数据平台：统一接入金融数据源，同时输出 Python SDK / REST API / MCP Server / Excel / Workspace
- [[x-community-notes]] — X社区笔记，无偿众包核查
- [[china-rumor-platform]] — 中国互联网联合辟谣平台
- [[awesome-design-md]] — VoltAgent 维护的 73 个现成 DESIGN.md 集合（75K+ ⭐）
- [[adk-python]] — Google 官方 Agent 框架 Python 版，code-first 多 Agent 系统，A2A 协议原生支持
- [[kagent]] — Kubernetes 原生 AI Agent 框架：CRD 声明式 Agent、多运行时（ADK/CrewAI/LangGraph/Go）、MCP+A2A 双协议、Helm 部署
- [[slack]] — Slack 深度研究：架构演进（LAMP→蜂窝）、实时消息系统、Bolt 框架、PLG 增长、工程文化
- [[zed-agent-architecture]] — Zed 编辑器 Agent 系统架构：8 crate 分层、ACP/MCP 双协议、NativeAgent + 外部 Agent、工具系统、注册机制
- [[zed]] — Zed 高性能多人协作代码编辑器：Rust + GPUI GPU 渲染、236 crate 模块化、AI Agent 原生、实时协作、ACP 协议
- [[orloj]] — "Agents are infrastructure" 多 Agent 全栈平台：声明式 YAML、8 CRD、治理审批、A2A 互操作、K8s GitOps、Go 单体

- [[langchain]] — LLM 应用开发框架，LangGraph 支持有状态 Multi-Agent 工作流（90k+ Stars）
- [[llama-index]] — 数据 Agent 和工作流框架，LLM 与数据的桥梁（36k+ Stars）
- [[crew-ai]] — 多 Agent 协作工作流框架，模拟人类团队协作（20k+ Stars）
- [[auto-gen]] — 微软开源多 Agent 对话工作流框架（35k+ Stars）
- [[dify]] — 开源 LLMOps 平台，可视化工作流编排（50k+ Stars）
- [[flowise]] — 低代码 LLM 应用构建器，基于 LangChain.js（30k+ Stars）
- [[langflow]] — 可视化 LangChain 工作流编辑器，可导出 Python 代码（30k+ Stars）
- [[n8n]] — 开源自动化工作流工具，400+ 集成（50k+ Stars）
- [[fast-gpt]] — 国产开源 AI 知识库与工作流平台（18k+ Stars）
- [[apache-airflow]] — 最成熟的工作流调度平台，1000+ Provider（37k+ Stars）
- [[prefect]] — 现代 Python 数据工作流编排引擎，Airflow 替代品（17k+ Stars）
- [[dagster]] — 现代数据编排器，Software-Defined Assets（11k+ Stars）
- [[kestra]] — 声明式工作流编排平台，600+ 插件（8k+ Stars）
- [[argo-workflows]] — Kubernetes 原生工作流引擎，CNCF 毕业项目（15k+ Stars）
- [[kubeflow]] — K8s 原生 ML 工作流平台（14k+ Stars）
- [[mlflow]] — ML 生命周期管理平台，Databricks 主导（18k+ Stars）
- [[metaflow]] — Netflix 人性化 ML 工作流框架（8k+ Stars）
- [[flyte]] — Lyft 云原生 ML/数据工作流平台，强类型（5k+ Stars）
- [[zenml]] — 可扩展 MLOps 框架，MLOps 连接器（4k+ Stars）
- [[langfuse]] — 开源 LLM 工程平台（Tracing+Prompt管理+评估，LangSmith 竞品，YC W23）
- [[bitnet]] — BitNet (bitnet.cpp)：微软 1-bit LLM 官方推理框架，权重量化到 1.58 bit（三值 -1/0/+1）
- [[devin-ai]] — Devin AI：首个 AI 软件工程师
- [[multica-a2a]] — Multica A2A Protocol 集成分析
- [[open-design]] — Open Design：开源设计项目概况
## Raw Sources
- raw/articles/competitive-analysis-2026.md
- raw/articles/ai4g-workflow-draft.md
- raw/transcripts/design-discussion.md

### raw/yitang/
- raw/yitang/AI口喷必修课-原文整理.md
- raw/yitang/高阶建模第一课-原文整理.md
- raw/yitang/业务公式驱动业务提升-孔源-原文整理.md
- raw/yitang/ai-shizhan-wanghuan-原文整理.md
- raw/yitang/obsidian-multi-agent-rebecca-原文整理.md
- raw/yitang/organization-as-product-lanyi-原文整理.md
- raw/yitang/diary-to-book-jiheng-原文整理.md
- raw/yitang/adapted-6plus1-rss-obsidian-xucong-原文整理.md
- raw/yitang/cross-app-ai-knowledge-base-lijiongjiong-原文整理.md
- raw/yitang/ai-prototype-design-cross-domain-bill-原文整理.md
- raw/yitang/skill-architect-jialaoshi-原文整理.md
- raw/yitang/26秋马-AI十倍速成长-原文整理.md
- raw/yitang/重新理解科学理念-原文整理.md
- raw/yitang/封装第一个好用的Skill-官方任务包01-原文整理.md
- raw/yitang/封装一个Partner-官方任务包02-原文整理.md
- raw/yitang/马易-Uppi-AI语音键盘开源分享-原文整理.md
- raw/yitang/AI场景第一课-原文整理.md
- raw/yitang/skill-encapsulation-ama-junlong-原文整理.md
- raw/yitang/Truman十大AI任务-原文整理.md
- raw/yitang/Vikki-从一次大航海到10倍拉升AI能力-原文整理.md
- raw/yitang/宁波-从0到1搭建AI数字员工团队-原文整理.md
- raw/yitang/宋子军-从0到1搭建销售智能体-原文整理.md

