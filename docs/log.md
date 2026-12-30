---
title: Wiki Log
created: 2026-05-04
updated: 2026-12-28
type: meta
tags: [log]
---

# Wiki Log

- 2026-12-28: 新增 `concepts/rsi-definition-and-conditions.md` — RSI 的定义与成立条件：RL、R&D 与递归自进化的区别（DeepSeek 分享对话的学习笔记）。来源：chat.deepseek.com 的分享对话（share_id 7cxkbuyg6oz1i4txnl，经分享接口取回全文，2026-12-28，三问三答约 8,500 字；它自己搜了 4 次、打开 15 页）。核对：对它打开的页面回原始材料比对——10 篇 arXiv 论文读摘要（2607.07663、2609.13406、2610.35193 另读 ar5iv 全文关键段；2607.07663 的 7.1 节追到"封闭系统三条件"出自 Schaul 的 boundless Socratic learning），2610.27610 沿用调研报告时的核对；Zenodo 22117763 用 API 取元数据；田渊栋访谈（腾讯科技 2026-07-15）和智源社区对谈实录（2026-09-23）读正文；CACM 那篇只用 Crossref 核到作者和日期（站点对脚本 403，"自我调节的剧场"引语未核实）。没有核对的：RSOLE、两篇科普文。覆盖：RL 与 RSI 的区别（2610.35193 表 2：常规机器学习、强化学习、元学习、AutoML、RSI 的三问对照）、加上 R&D 的四方对照、六个必要条件及各自的可信度档位、证据面（元分析 2612.14864：55 项研究 720 条序列，多轮循环 +0.35 对数几率、区间含退步、三轮后递减；审计研究 2610.27610：只有 22% 复跑两遍）、六种失败模式与防线、对 RSI 平台的六条含义。核心洞察：**"是不是 RSI"可以用两个旋钮判断——改进机制在不在 agent 内部、改进标准锚不锚在 agent 之外；现有方案（SIA、rLLM、Reef）的改进器都是外部工具，属于有界自改进，而第二个旋钮恰恰不能拨过去，独立验证是整个体系的地基**。另记：对话引用的十篇 2026 年定义与条件类论文，调研报告 open-source-survey-v2.md 一篇都没收。更新 `index.md`（+1 concept；页数按实际页数写 214——此前索引写 214 而实际只有 213 页，多记了 1）。confidence: medium。
  关联 [[rsi-definition-and-conditions]]、[[index]]、[[openrsi]]、[[sia]]、[[rllm]]、[[reef]]、[[rd-agent]]、[[openevolve]]、[[ai-agent-ecosystem]]

- 2026-12-27: 新增 `concepts/yitang-songzijun-sales-agent.md` + `raw/yitang/宋子军-从0到1搭建销售智能体-原文整理.md` — 宋子军·从0到1，如何搭建一个销售智能体（一堂本届大航海 0292 号案主分享；讲者：加入一堂两年/学分 740/2026 春季大航海 3 个月做出 6 款软件获突破先锋奖/前互联网公司技术负责人/现软件公司技术合伙人/企业落地 AI 转型教练）。来源：飞书 wiki（harness.js 抓取 yitanger.feishu.cn/wiki/WLBQw4wYtiB1Sqk74eGcte3enff，1168 个块 → 19023 字，一次通过 validate）。抓取过程：harness 首次只抓到 7602 字、后半五节（做减法/搭建 SKILLS/搭建智能体/Skills or Agent 判定/何时升级）全丢——根因是 extractAccum 开头读一次 scrollHeight 当终点，而飞书 docx 边滚边渲染、容器高度从 24k 涨到 41k，滚完直接跳底只拿到尾屏；本次修了 harness.js（按 scrollTop 不再前进判到底、滚动途中按 data-block-id 采集块序列并渲染成 Markdown、图片在滚动中采集落盘、截图改滚真实容器），重抓后文字 2.5 倍、66 张图全部取回、截图 62 段（旧逻辑 wiki 页只能截 1 张）。补采：逐张查看关键图（双三角官方图/相关方矩阵/系统架构/MCP/Skills/ReAct/Y 模型 STEPS）；3 个画板嵌入块用 Playwright 元素截图转录（销售九阶段旅程曲线/预测下一个 token 演示/自动化光谱）；点开预览窗下载两个附件 zip（skill-engineering 6 文件、agent-engineering 7 文件，只读通读 13 个文本文件、未执行脚本）；两段对比视频（00:27/00:28）未能抓取；相关方矩阵与 SOP 表的单元格讲者已打码，只转录表头。覆盖：开场成果（电力/企业协同智能体，自用的古越·宁远·罗易·微信信息整理员）；项目背景（新能源并网设备公司 17+2 人、销售投入 <30%、报价 Excel 在群里飞、经验在老销售脑子里、CRM 填不进去）；热身（5+1 散点解法、双三角 6 要素、软件≠软件工程的造车段子、是什么/怎么做/为什么）；人类三角（销售 9 阶段模型 + 7 列相关方矩阵 + 制度激励是基石）；AI 三角七件（大语言模型/提示词十问/知识库五问与高老师「知识的流动比知识本身更有价值」/搜索引擎/MCP 9→6/Skills/智能体 ReAct 循环）；系统架构与 FDE/OPT 边界（两种不可行、只做上层整合、「确定性骨架 + Agent 节点」）；落地三步（做加法拆到九阶段×九要素 SOP 表并对应 Y 五步法 → 做减法第一阶段必做列表 a–g 与招标信息管理/意图分析/做标书提效 → 工程化）；工程化搭 Skill（K4 标杆案例匹配规格表、五判据五排除、drafting-case-pitch 样例、六要素、9 条反模式、三层评测）；工程化搭 Agent（Agent = Model + Harness、sales-copilot 规格表、四判据 3✅1❌、四红线、五要素、9 条反模式、终态/过程/业务三层评测）；Skills or Agent 六条判定与一句话提问、四条升级触发；两个附件里正文没展开的要点（六步/五步流程、升级已有 Skill 专用流程、自由度四档、确定性骨架模板、「升级不是重写」、层级混淆排查、WorkBuddy 落地映射）。核心洞察：**搭企业级智能体的顺序是反直觉的——先把人类一侧建模（九阶段×七方矩阵），再拆到「谁在什么场景遇到什么困难」的 SOP 表，再做减法只挑最痛的切片，到这一步才轮到「搓」；搓的时候最大的判断力花在「这个切片该是 Skill、Workflow 还是 Agent」：一个宿主 Agent + N 个切片 Skill，硬规则一律下沉脚本或 harness 不赌模型自律，生产里跑得稳的永远是「确定性骨架 + Agent 节点」。与宁波篇对照：宁波自下而上拼积木、宋子军自上而下先建模再切片，两条路最后都落在「让人只干人该干的事」**。更新 `index.md`（+1 concept、+1 raw、页数 212→214）。confidence: high。
  关联 [[yitang-songzijun-sales-agent]]、[[index]]、[[yitang-dual-triangle]]、[[yitang-y-model]]、[[yitang-skill-encapsulation]]、[[yitang-ningbo-ai-digital-employee-team]]、[[mcp-protocol]]、[[a2a-protocol]]

- 2026-12-22: 新增 `entities/rllm.md` — rLLM：伯克利 Sky Computing Lab 开源的 agentic RL 训练与评测框架（Apache-2.0，没有发布到 PyPI，只能从 git 安装，`pyproject` 版本 0.3.0.pre）。来源：仓库浅克隆（main@61cbf29，2026-12-17，只读未执行），README、pyproject、LICENSE、Dockerfile、CI 配置和模型网关的 README 一手阅读；docs 下 core-concepts 的 tasks、episodes-trajectories-steps、harnesses、sandbox、training、cli-and-ui 和 backends 的 comparison 逐篇亲读；两个注册表 JSON、训练算法的配置类、统一训练器、CLI 命令表、hooks 的隧道逻辑、harness 的启动命令、网关的中间件与数据模型逐文件核对；harness 接入与网关、训练器与算法与评测、沙箱与引擎与数据与 CI 三块由只读子代理梳理，写进页面的断言逐条回源码抽查；star、fork、创建时间取自 shields.io 徽章的约数，tag 用 `git ls-remote` 查远端，PyPI 用其 JSON 接口确认没有 rllm。覆盖：定位与规模（`rllm/` 289 个 Python 文件 62,159 行）；整体架构与一次训练循环的六步；12 个现成 harness 及各自的免审批方式，轨迹由网关重建而不是解析日志；Harbor 兼容的两种任务形态、验证器的四种声明、奖励文件的查找顺序、oracle 冒烟测试、可选的用户隔离；四种沙箱后端、快照与预热队列；verl、Tinker、Fireworks 三个训练后端、五个优势估计器、蒸馏与 SFT；66 个数据集的构成、评测命令、"评测到筛选到 SFT"的回流；安全模型；项目结构、技术栈、构建与使用、8 条设计权衡、生态关联。核对中改正了三处：昨天扩展版调研报告里写的"rLLM 没有 git tag"是浅克隆造成的误判，远端其实有 4 个 tag，报告已改正；`rllm train` 命令行把后端写死成 Tinker，README 的"一个旗标切后端"在命令行上不成立；`gateway_api_key` 注释里设想的"公网网关只下发令牌"在仓库里没有任何实现。核心洞察：**rLLM 把"不改 agent 代码也能拿到 token 级训练数据"做实了，靠的是两件事：模型网关按会话路由并在中间件里注入 logprobs，以及把训练用的 Step 从网关 trace 重建而不是去解析各家 CLI 的日志；它的任务模型（纯数据的 Task、Harbor 兼容的两种形态、统一的 Runner、跟着数据集走的验证器）是可以直接借用的接口设计。它的默认值面向可信研究环境：所有 CLI harness 以自动确认的模式启动，Docker 沙箱不断网、不设限额，网关没有鉴权、选远程沙箱时还会自动开公网隧道，真实的 provider key 被传进沙箱**。更新 `index.md`（+1 entity、页数 211→212）。confidence: high。
  关联 [[rllm]]、[[index]]、[[slime]]、[[reef]]、[[sia]]、[[openrsi]]、[[claude-code-execution-security]]

- 2026-12-21: 新增 `entities/sia.md` — SIA (Self-Improving AI)：Hexo 开源的"自改进 AI"框架（MIT，PyPI 包名 sia-agent，论文《SIA: Self Improving AI with Harness & Weight Updates》的官方实现）。来源：仓库浅克隆（main@7fd04d0，2026-08-26，只读未执行），README、SECURITY、pyproject，以及 docs 下的 configuration、architecture、evaluator_design 一手阅读；orchestrator、cli、config、run_setup、layout、context_manager、agent_reference 和各任务评测器的关键段落逐文件亲读；任务与评测、提示词与 agent 实现与配置、测试与控制台与 CI 三块由只读子代理梳理，写进页面的断言逐条回源码抽查；PyPI 发布历史与 arXiv 摘要取自各自接口，star 与 fork 数取自 shields.io 徽章的约数（GitHub API 限流）。覆盖：定位与规模（61 个 Python 文件 9,514 行）；三个角色与一次运行的六步流程；两种改进焦点（harness 与 weights，后者绑定 tinker-cookbook、Tinker 和 Modal）；提示词里的硬规矩；四个内置任务与评测契约（GPQA 评测器不罚缺失答案，spaceship-titanic 没有 evaluate.py）；安全模型（默认不沙箱、继承环境变量、bypassPermissions）；profile 与 provider；项目结构、技术栈、构建与使用、8 条设计权衡、版本与路线、论文与 README 两种口径的结果、生态关联。写作中改掉自己的一处数错（6 月初发布的是四个版本，不是五个）。核心洞察：**SIA 是"agent 改进 agent"这条路线里小而完整的样本：改进者固定，被改进者是一段普通脚本，循环的信号全靠 evaluate.py 写出的 results.json，所以评测器就是任务规格；它的文档对这一点认识清醒，自带的 GPQA 评测器却不罚缺失答案，提醒使用者先审评测器再跑循环；默认配置面向可信研究环境；README 的"对基线"数字与论文摘要的"对此前 SOTA"数字口径不同，页面上分开列**。更新 `index.md`（+1 entity、页数 210→211）。confidence: high。
  关联 [[sia]]、[[index]]、[[rd-agent]]、[[openevolve]]、[[openrsi]]、[[reef]]、[[claude-code-execution-security]]

- 2026-12-21: 新增 `entities/cowagent.md` — CowAgent：zhayujie 开源的"个人 AI agent 与 Agent Harness"（MIT，前身 chatgpt-on-wechat，v2.3.1 发布于 2026-12-16）。来源：仓库浅克隆（master@7ff131b，2026-12-21，只读未执行），README、LICENSE、CONTRIBUTING、SECURITY、pyproject、CI 配置，以及架构、版本总览、微信、外部 agent、自进化、Deep Dream、Chat API、电脑操控、Coding Plan 等文档和 `eval/README.md` 一手阅读；agent 主循环、权限与安全、记忆与自进化、团队与技能、启动与渠道与插件、模型层、Web 控制台与 CLI 与云端客户端、桌面与移动端与评测与发布八块由只读子代理梳理，写进页面的断言逐条回源码抽查；star 与 fork 数取自 shields.io 徽章的约数（GitHub API 限流），PyPI 上的 `cowagent` 只有 0.0.1 一个版本，实际靠源码安装。覆盖：定位与规模（1,443 个 Python 文件约 28.6 万行，测试占 44%）；整体架构与一条消息的流程（系统提示拼装顺序、工具循环、预算与裁剪、steer / cancel）；记忆、知识与自进化（三层记忆、Deep Dream、RRF 混合检索、dulwich 版本化与同步、自进化的触发条件与克制设计）；多 agent 团队与 ACP 外部 agent；技能格式与来源；安全模型（权限三档、参数级检查的兜底、可选沙箱、外部内容标记、访客页）；作者自报的五组评测；渠道、四种部署形态与云端客户端上报的内容；项目结构、技术栈、构建与使用、8 条设计权衡、版本与路线、生态关联。抽查中改正了四处：提权评测的防护是累积叠加，且数字只在 macOS 上跑过；访客联网是"可整体关闭、放开域名需主人确认"而不是域名白名单；`MEMORY.md` 的写入者表述；自进化的写入范围。核心洞察：**CowAgent 是把"聊天机器人接微信"一路长成完整 Agent Harness 的样本：渠道、记忆、技能、团队、权限都长在一个 Python 进程里，靠本地 Markdown 文件和 SQLite 支撑；工程上的亮点是克制——权限默认从严、沙箱与外部内容标记作为可选加固、自进化默认沉默且可撤销、云端客户端默认不启动；需要警惕的是它的兜底逻辑——没有配置文件的源码或 Docker 部署、权限检查抛异常时都会落到 full-access，Windows 上没有沙箱；开启 LinkAI 云端后上报的配置摘要里带渠道密钥和管理密码**。更新 `index.md`（+1 entity、页数 209→210）。confidence: high。
  关联 [[cowagent]]、[[index]]、[[qwenpaw]]、[[swarmclaw]]、[[acp-protocol]]、[[mcp-protocol]]、[[claude-code-execution-security]]

- 2026-12-21: 新增 `entities/openrsi.md` — OpenRSI：Frontis AI 开源的递归自改进研究计划（OpenMLE 与 EDL 被 ICLR 2027 接收，EEMA 进 EMNLP 2026；代码、权重与 SFT 数据均为 CC BY-NC 4.0，仅 EDL 原创代码为 MIT）。来源：仓库浅克隆（main@6308c33，2026-12-21，只读未执行），README、LICENSE、NOTICE、docs 下 results / training / release 三篇、EDL 及两个训练子项目的 README 与配置一手阅读；Gym、Evo、EDL、ERL 四块由只读子代理梳理，写进页面的断言逐条回源码与文档抽查（RL 惩罚一处我初稿把状态码写成了奖励值，按 `generate_mle.py` 改正为作弊与缺验证输出 -0.5、空代码 -1；子代理说的"bootstrap key"在源码里实为 `verify_api_key` 写死的单个 key，已核实后记入页面，值未抄录）；权重与数据集许可标签取自 Hugging Face 接口，star 数因 GitHub API 限流未核实。覆盖：定位与规模（787 个 Python 文件约 18.2 万行，无 CI）；整体架构（训练期 Gym → SFT → RL → Frontis-MA1，测试期 OpenMLE-Evo 与 EDL 两条线）；四个组件；一次搜索的流程（四个算子、沙箱 `##SCORE##` 回传、程序库三因子选父代、按排行榜折算奖牌）；训练任务、语料与超参；EDL 的证据记录、OEC 策略与三个示例域；作者自报结果表及文档自划的三条边界；许可（CC BY-NC 陷阱、任务只放出 1,415 / 5,758 个完整包）；项目结构、技术栈、构建与使用、7 条设计权衡、版本与路线、生态关联。核心洞察：**OpenRSI 把进化搜索的四个算子当成模型的母语——SFT 和 RL 都围绕测试时要用的同一套算子，奖励只认沙箱里的真实执行分数，因此模型与 harness 深度绑定，系统成绩不能当纯模型增益；规模靠自动转换 Kaggle 任务换来，代价是四分之三的任务数据不能随附发布；EDL 与 OpenMLE-Evo 是两套互不耦合的代码；许可证决定了它适合研究与复现，不适合直接商用**。更新 `index.md`（+1 entity、页数 208→209）。confidence: high。
  关联 [[openrsi]]、[[index]]、[[reef]]、[[slime]]、[[openevolve]]、[[rd-agent]]、[[skill-self-evolution]]

- 2026-12-21: 新增 `entities/agentteams.md` — AgentTeams：AgentScope 团队开源的"协作式多 agent 运行时平台"（Apache-2.0，前身 HiClaw）。来源：仓库浅克隆（main@a700aba，2026-12-20，只读未执行，git 子模块未签出），README、AGENTS.md 的技术栈与设计原则、Helm values、发布公告与 changelog、harness 接入指南一手阅读；控制器、harness 与运行时、Manager 与插件、交付与历史四块由只读子代理梳理，写进页面的断言逐条回源码与文档抽查（子代理把 Manager 技能数报成 17，实际 18，以清点为准）；star 与 fork 数取自 GitHub API（2026-12-21 查询成功）。覆盖：定位与规模（controller 358 个 Go 文件约 11.2 万行、测试约 12.6 万行，Python 约 10.5 万行）；整体架构（controller 内含 Higress / Tuwunel / MinIO / operator，Manager 与 Worker 经 Matrix 房间协作）；一项任务的流程（create → plan → begin → submit → accept / reject → complete，TeamHarness 九状态转移表）；核心概念（Harness 契约、Worker、Team、Human、Manager、角色与 L2 / L3 权限、Loop、状态分层 L0–L4、嵌入模式）；运行时表（QwenPaw、Codex / Claude Code、Hermes、DeepSeek Harness、OpenHuman、OpenClaw 仅兼容）；四条设计原则与五条护栏配额；安全模型（凭证隔离、提示词签名、模型授权、技能扫描的 K8s 缺口、审计）；Manager 与插件（18 个技能、TeamHarness 9 个 MCP 工具、WorkerFlow、插件两种形态）；项目结构、技术栈、构建与测试、8 条设计权衡、版本与路线、生态关联。核心洞察：**AgentTeams 不实现 agent，只做编排与治理——运行时按 Harness 契约接入、可按角色混用；聊天室即总线，agent 间没有隐藏调用；真实密钥不下放，Worker 只有 consumer token；本机与 Kubernetes 同构（嵌入 kine + SQLite）；代价是六套适配、任务状态机双份、默认路径偏阿里系**。更新 `index.md`（+1 entity、页数 207→208）。confidence: high。
  关联 [[agentteams]]、[[index]]、[[qwenpaw]]、[[agentscope]]、[[kubernetes-agent-platforms]]、[[reef]]

- 2026-12-21: 新增 `entities/qwenpaw.md` — QwenPaw：AgentScope 团队开源的"个人 AI 助理工作站"（Apache-2.0，PyPI `qwenpaw`，前身 CoPaw）。来源：仓库浅克隆（main@81fe928，2026-12-21，只读未执行），README、pyproject、Makefile、CONTRIBUTING、RELEASING、design.md、人格模板与技能目录一手阅读；agent 核心、应用与渠道、安全、插件与提供方、前端与交付五块由只读子代理梳理，写进页面的断言逐条回源码抽查；PyPI 版本取自 JSON 接口，star 数因 GitHub API 限流未核实。覆盖：定位与规模（`src/qwenpaw/` 1226 文件约 43.2 万行，测试 1125 文件约 44.2 万行，36 个一级子包）；整体架构（渠道插件独立进程 → UnifiedQueueManager → FastAPI → Runtime 8 阶段 → QwenPawAgent → PolicyGuardedTool → 策略 / 守卫 / 沙箱）；一条消息的旅程；核心概念（工作区、人格文件、Skill、五种模式、自定义循环闸门、三层记忆、Provider、Harness、PawPort、PawApp）；五层安全及三处代码与文档不一致；插件与生态（19 种注册点、18 个渠道插件、4 个市场来源、QwenPaw-Flash / QwenPaw Local / Piccolo）；与 OpenClaw 的关系（按仓库自述：人格机制 inspired by OpenClaw、技能元数据命名空间、ClawHub、real-behavior-proof 移植）；项目结构、技术栈、构建与测试、8 条设计权衡、版本与路线、生态关联。核心洞察：**QwenPaw 是 AgentScope 的产品级落地——不自写循环，只继承框架的 Agent 并把权限换成自己的 PolicyGuardedTool；一切皆注册点，渠道已全部插件化，但基座依赖仍重；安全五层齐全而默认偏宽松（AUTO 等级只查显式列出的工具、ShellEvasion 默认关、bwrap 不隔离网络、Console 默认不开鉴权）；与 OpenClaw 代码无关但人格与技能约定兼容**。更新 `index.md`（+1 entity、页数 206→207）。confidence: high。
  关联 [[qwenpaw]]、[[index]]、[[agentscope]]、[[acp-protocol]]、[[reef]]、[[langfuse]]

- 2026-12-21: 新增 `entities/reef.md` — Reef：Human-Agent-Society 开源的"持续自改进 agent 基础设施"（Apache-2.0，PyPI `reef-infra`）。来源：仓库浅克隆（main@6e7e7bc，2026-12-20，只读未执行），README、`reef/README.md` 分层图、概念文档与词汇表、各 recipe 结果页一手阅读；训练、harness、部署、存储、推理评测、外围六块由只读子代理梳理，写进页面的具体断言逐条回源码抽查；PyPI 版本取自 JSON 接口，star 数因 GitHub API 限流未核实。覆盖：定位与规模（`reef/` 800 文件约 18.1 万行，测试 674 文件约 21.1 万行）；四层架构（Entry → Control → Domain → Foundation，测试强制）与七个服务；一次完整循环（调用 → 回执 → 上报 → work queue → 采样 → 训练 → 激活规则 → 换权重）；核心概念（Deployment / Scenario / Recipe / Algorithm / Record / Artifact / Commit / Component）；四个训练后端（slime、tinker、spindle_full、harness）与内置算法；harness 进化（8 个适配器、文本树禁密钥、`GET /reef/harness`、capture 代理、Harbor 评测）；存储与运维（SQLite / PostgreSQL、租约、控制租约、git-LFS / HF 版本仓库、流量拆分与回滚、沙箱、可观测、Semantic Router、12 种扩展点）；技术栈、构建与测试、9 条设计权衡、版本与各 recipe 的作者自报结果、生态关联。核心洞察：**Reef 把"agent = harness + 模型"两者都做成可版本化、可回滚的组件，学习闭环包在现有 agent 外面（只记录不训练是默认，mount recipe 才开始学）；训练从不激活版本，上线只由激活规则决定；结果页多为单次运行，Meta-Harness 没超过上游、ReasoningBank 无测量结果，均如实标注**。更新 `index.md`（+1 entity、页数 205→206）。confidence: high。
  关联 [[reef]]、[[index]]、[[slime]]、[[agentscope]]、[[rd-agent]]、[[openevolve]]、[[deepseek-harness]]

- 2026-12-21: 合并冲突解决 —— 拉取 origin/main 时 `index.md` 出现两处冲突（frontmatter `updated` 与 "Last updated / Total pages" 行：本地 2026-12-18 / 203 页 vs 远端 2026-12-13 / 205 页）。处理：日期取 2026-12-21；总页数按合并后实际文件数取 205（concepts 103 + entities 94 + comparisons 8，与条目数一致）；两侧新增条目全部保留（本地 rd-agent、agentscope；远端 yitang-vikki-ai-climb-y-voyage、yitang-ningbo-ai-digital-employee-team）。核对：`log.md` 自动合并无残留标记，远端新增 6 行全部在。confidence: high。
  关联 [[index]]、[[SCHEMA]]、[[rd-agent]]、[[agentscope]]、[[yitang-vikki-ai-climb-y-voyage]]、[[yitang-ningbo-ai-digital-employee-team]]

- 2026-12-13: 新增 `concepts/yitang-ningbo-ai-digital-employee-team.md` + `raw/yitang/宁波-从0到1搭建AI数字员工团队-原文整理.md` — 宁波·从0到1搭建 AI 数字员工团队——像拼积木一样把团队搭起来（一堂学员直播分享+问答；讲者：2023届学员/1700+学分/非技术出身的业务侧实践者/教育培训业务）。来源：飞书 wiki（harness.js 抓取 v1zbszxgw79.feishu.cn/wiki/Oxkew5ktfiJcI9kckJTcVPyVnNd，13925字，一次通过 validate；本次仅取文字——Y模型图、画板、智能体产出截图与两个附件安装包未抓取，原文页以〔整理者注〕标位，抓取缺失的列表序号已按上下文补全）。覆盖：出发点（教育培训业务想做小红书引流，几次启动几次搁置，真动手时冒出11个问题：用户是谁/业务该怎么做/发什么/真人出镜/图文or视频/合规/怎么复制爆款/能抄什么/用户关心什么/对标账号/和谁竞争流量；转折=旧手机让AI连接+交代业务逻辑做完整调研→31万字报告：720份笔记/137个账号/319条评论/23个板块）；五块积木一卡点补一块（①平台失忆：Windows上Hermes重启后对话/Agent/上下文全丢→用YAI单点调研Partner查崩溃情形→搓技术岗Agent「Tech」查后台找根因做安全加固→固化成Skill每次更新后重跑；②数据给不到AI、当一周传话筒→双三角里数据是AI侧最麻烦的一块+引Truman「不要让人成为AI的阻力」→数据资产管理员Agent「DAS」原文件不动只登记+统一索引+每日审计增改删→扎心发现「索引是真的但AI不会自动加载」→三层按需分配：必知必会一页纸写进常驻记忆（幻觉率大幅降低）/岗位知识包/统一索引清单按权限读原文，后续补权限分层+图片审计+向量检索；③本地没有的数据：用YAI调研两次发现又是搬运工、浏览器指挥Partner低效不稳定「Partner是给人用的不是给AI用的」→参照YAI单点调研Partner+OSCAR模型自搓单点调研Agent目标七成→内部有查索引/内部没有交调研员，体会「AI和AI之间交流更高效丝滑」；④手机APP抓不到：AI连旧手机遇输入法等问题→把手机型号与系统版本发给AI先调研手机再做使用手册→首次产出很散但验证「人一条条看的信息AI能拿回来」；⑤调研Agent不懂运营：搓运营Agent「Sisi」先判断找哪些数据/去哪看/找什么账号比/哪些热闹却答不了问题→拆题交调研员取证→审材料缺哪块再补→小红书调研闭环）；穷尽式调研本质（围绕一个业务的具体决策，找出一旦漏掉就可能做错选择的关键信息，再提出优化决策结果的假设和模型；四要素=有业务有产品/有明确目标/找出关键信息/提出假设和模型，基本符合Y模型）；积木观（「为什么别人的AI干那么多事而我的AI像个玩具」——坚持用坚持搭；日常三动作：开源模型让AI装试留删/插件介绍扔给AI讲贴合度/散步想还能怎么解决再让AI做）；彩蛋（五步法智能体搓两个月：先调研再分析、不拍脑袋不圆场、集成ROI；本质洞察智能体：眼下真正要解决的是什么/哪几个因素一变结果才变）；问答（索引不自动加载的根因=各平台优先自家方案→统一平台把Codex打包成agent「劳务外包进公司按制度执行」+两个角色DAS/CHO三个动作（审计更新索引/写进配置文件必须先查索引/专项文档做专用工具包且不让CHO直接动手以统一版本管理）；交接=router只管流程定标准盯进度验收不干活、worker按标准干，验收必须外部化三要求（完全独立是自家人/只做编排上下文干净/换模型）+GEV门控代价是低效循环，DeepSeek Harness传任务包工作标准vs Hermes传任务看板；审计=新增更新登记+无效失效标注、不推给所有agent建入索引自己查；隔离=敏感岗位只配本地算力/工作区分开/审计管理员只许本地算力；memory约2000–2200字vs agents.md约22K、写进设定文件只是原则说明要进长期记忆才当规则；调研查够了靠底层框架、标准由人定「人只干三件事给目标定标准验收，AI是运动员不是裁判员」、先带AI做一次最佳实践再写成可量化标准清单、手机端要求模拟人工操作别查后台否则封号；换业务=先判断信息在不在网上、抓不回就线下/访谈「调研不是唯一获取信息的手段」、骨架沿用角色+记忆+核验规则只重做采集入口、单次调研2–3天约30元；公司内多人用=先分清不想用/不好用/没入口、培训+调优比产品重要、先接飞书bot验证爱用再做工作台）。核心洞察：**这套团队不是设计出来的是逼出来的——每次人发现自己成了AI的阻力（传话筒/搬运工/刷手机的人）就补一块积木；数据靠「分层常驻+索引拉取」而非全量推送，协作靠「判断与取证分离、router与worker分离、验收外部化」；穷尽式调研=围绕具体决策用大量事实撑住假设与模型，本质是Y模型**。更新 `index.md`（+1 concept、+1 raw、页数 203→205，沿用 2026-12-06 的计数口径）。confidence: high。

- 2026-12-06: 新增 `concepts/yitang-vikki-ai-climb-y-voyage.md` + `raw/yitang/Vikki-从一次大航海到10倍拉升AI能力-原文整理.md` — Vikki（张漫）·从一次大航海，到10倍拉升AI能力（第五次一堂直播分享；讲者：前10年千亿上市企业内容营销负责人、Vikki V-Work创始人、一堂学分2414/Y30/MBA三营MVP兼助教、两次大航海MVP）。来源：一堂飞书 wiki（harness.js 抓取 yitanger.feishu.cn/wiki/Qe9RwMybsiEestkFhoecfHsSngg，15216字，一次通过 validate；另补慢滚+拦截图片响应取回184张原图+91张容器截图Vision OCR 59k字——本文档大量框架只在图里，正文仅1张头像图，沿用2026-11-29 Truman篇的自采图片管线）。覆盖：主线一「AI爬山三关」（心态：新奇→兴奋→焦虑三阶段、越看越焦虑根因严重知行不合一、问题驱动建「AI子弹库」、从外部信息主导翻转为需求主导；场景：三次「没过」迭代——①找最佳实践学一堂落地场景假设清单（生成式AI·场景敏感性训练清单五大类）+AI大航海48小时共创319条假设池（调研86/内容提效84/知识管理66/销售19/天马行空21）②缺螺旋上升→一页纸作业倒逼最小MVP、团队×5倍产出、里程碑模型逼出0.1版知行合一③缺底层逻辑→「AI的强大不会自动变成你的强大」、只有底层原理研究够清晰才不被上层信息带着跑（OpenClaw→Hermes→Personal AI叙事疲劳）；体系三层：认知层（幻觉机制=逐字概率预测非资料库、低频孤立事实猫狗生日类比、温度参数事实性幻觉vs发散性联想机制重合不是一回事、创意可用带0.7-1.1更高结构崩坏、低温不杜绝知识缺失型幻觉、「请你不要编造」是要求不是保证、幻觉vs计算错误补救不同——缺事实补来源算不准用计算工具判断分歧摆依据、RAG不消灭幻觉要交依据核对原文「一个链接只能证明它给出了链接」、同一问题答案不同=多候选表达路径+上下文差异两种变化、「创意给探索空间事实给证据校验」）+工具层（Feature思维最小原子化AI能力单位、提示词/Skill/工作流/Agent四层各解决一次性任务/明确方法常复用/编排已知步骤/目标清楚下一步由里程碑决定、可嵌套组合、有边界选ROI最高、复杂Skill不一定结果最优）+协作层（AI产出多人类更累、「当AI生产效率大于人类决策效率时人的组织会发生混乱」、每次自问目标=增加内容/推进业务/减少负担、人机组合不会自动超过更好一方、双三角六格当检查清单填满不保证成功、手搓高配版得到发芽案例——随口喷思考→按自己思考逻辑反馈→沉淀私有数据库））；主线二「用AI重构业务做V-Work」（人类三角存量10年经验+亲做500条视频35万粉+3500用户23期线上课10期线下课；AI机会=消除用户知道→做到的Gap；三难点内核/还原手感/持续稳定；AI三角：场景收拢定位/选题/成稿/发布四板块找第一步最刚需、基本功纵贯底层AI架构数据库-中间层数据调度harness设计-上层提示词Skill设计、数据护城河「模型差距继续缩小数据差距继续拉大、AI的上限从来不是模型本身而是结合业务深度的数据」、四类数据（课程内容/直播案例/最佳实践/真实数据——客户访谈咨询诊断交付成交流失）、数据三件事：清洗（脱敏/概念修正/时效迭代）拆分（原子级知识点判断规则步骤边界条件+按流程问题类型难度行业角色多维切+规则示例分开存：规则做判断示例供采样）沉淀（分层体系打标签标来源标可信度+任务场景映射）；最终产出三场景（无灵感两轮对话出选题不换窗成稿/一句灵感调用业务记忆2-3轮成稿/三五万字逐字稿操盘手视角找选题链接原话不换窗成稿）、产品形态内容总管+15专家团五分组+对话历史149+沉淀区11、约8000次测试每次都在找三角哪部分不够、引Truman「你的AI水平由你拆双三角用双三角的水平决定」、生图/会员裂变/剪辑三工作台）；主线三「用Y模型跑AI Native大航海」（前三次复盘：视频号个体带动完成自己IPO但无共建只带刻意练习→AI大航海充分共建但参与深度不够推动缓慢结束才进入状态→商业大航海起手快产出V-Work雏形与内核但组织化运营太重两三月精力无法内外兼顾；第四次回归认知迭代行动；五步范式：①找准内核边界（Y模型范围和目标「先有个篮子」；AI短片五维拆解：内容形式/产品×场景/购买链路/成本结构/资产复用→收拢【AI创意广告片】；背景V-Work只覆盖文字端视频形态逃不掉+ToB交付发现大量AI短片需求+市面产品差在缺创意板块打磨都在卷后端稳定性）②找1.0版本认知（Y模型最难一环=质变点，时间紧用专家访谈/专家贡献速成如柴教练数字人开源成功要素）③理论挖掘循环（左叉，观察员近1000人全场最多+SABC排序筛选+专家交叉验证评分看见更多高质量果子）④实践验证循环（右叉，假设驱动定性定量，创意→脚本→提示词细化→生图→生视频大量对比迭代=人类推动Better PK）⑤螺旋上升1.0→N.0正负反馈由实践结果修正；组织配套=飞轮核心：构建组织循环是成本问题不是认知问题（两大难点：此刻的组织能否支撑住——资源有限日常交付困难就没精力评审复盘会/人的驱动能否顺畅——有了模型工具团队不会自动执行核心是人愿不愿意当成额外负担则认知迭代质量大打折扣；路禹「如果这个目标足够重要那就要舍得花组织成本去实现本质这还是一种决策」；做法=组队时邀请组织推动力强伙伴做保障（组建会议/面向观察员分享/调动主观能动性/给观察员价值/保证创客有效性/认知沉淀/推动快速迭代）+柴教练工作台DEMO；解法=先做最小循环（复盘会+知识库）MVP证明价值再逐步升级「整个Y模型都是动态的」）；三句总结（AI学习落地先从小的循环开始是捷径/双三角价值=AI时代找到人机协作范式让AI成为AI让人成为人/Y模型价值在AI时代更高因为AI拉平下限时追求高限才是人该做的事）。核心洞察：**三关是循环不是直线——心态关把焦虑转成弹药（问题驱动+子弹库），场景关三次没过（假设加法→一页纸减法→底层逻辑锚定），体系关三层跃迁（认知/工具/协作）；双三角是日常检查清单、Y模型是团队工作范式；AI的强大不会自动变成你的强大——差距在拆用双三角的次数与业务深度数据的护城河**。更新 `index.md`（+1 concept、+1 raw、页数 201→203）。confidence: high。
  关联 [[yitang-vikki-ai-climb-y-voyage]]、[[yitang-dual-triangle]]、[[yitang-y-model]]、[[yitang-ai-10x-flywheel]]、[[yitang-scene-star-model]]、[[yitang-skill-encapsulation]]、[[yitang-partner-encapsulation]]、[[adapted-6plus1-rss-obsidian-kb]]、[[yitang-truman-ten-ai-tasks]]、[[yitang-ai-content-industrialization]]、[[kecheng-to-ai-tool]]

- 2026-11-29: 更新 `concepts/yitang-truman-ten-ai-tasks.md`（下半场并入，升级为全十关单页：新增「全景·十项挑战」表、前置认知、任务6-10、三条线归纳）+ 扩充 `raw/yitang/Truman十大AI任务-原文整理.md`（追加下半场全文 + 图片位置标记 + 图片内容补录，补 frontmatter，总29857字）。来源：一堂飞书 wiki 下半场（harness.js 抓取 yitanger.feishu.cn/wiki/Q49ewaXj1i023oky8GdcLyn7nTf，17944字，一次通过 validate）；上半场为 2026-11-01 已归档的 Qqwjw4EPpi6IC6kQo8FcZLuZnzf。注：本文档大量框架内容只存在于图片里，正文抓取拿不到——harness 的 `--screenshots` 对 wiki 页无效（只滚动 window，仅得 1 张），改用接受 URL 参数的旧脚本 `scripts/scraper-feishu-wiki-target.js` 定位内部滚动容器截得 89 段 + Vision OCR，并拦截图片响应取回原图，逐张转写。覆盖：下排为什么难（依赖「整理自己=双三角」与「整理上下文=知识库」，第二排依赖第一排）、十项挑战基础版/挑战版官方定义（图）、角色三条基础原理（①角色是更上一层的封装—AI层级vs人类工作层级五层：LLM层做好对话/Agent层做好项目/资产层管好业务/龙虾层带好员工/编排层练好团队，图注「把核心能力构建在不变的事情上」；②其实就是几个文档—龙虾IDENTITY/SOUL/USER，各平台本质无区别；③一页纸黄金文档—不依赖平台自由迁移）+封装三层（助理层/专家层/分身层）、任务6 Agent助理（最简单：关于Ta+关于你口喷干净→一句提示词出60分一页纸，入口WorkBuddy零门槛，边界=只写长期底层通用上下文；进阶：事务/学习/协作三方向对应当下主要矛盾，像写JD一样写职位说明；高阶：调研+知识+工具+分工四维度封成2000-5000字，Partner策略「定目标控节奏做纠偏」+喷干净/发文档/开知识库/用CLI；挑战：给360的通用画像OPT五角色—情报调研/学习助理/需求洞察/团队诊断/核心决策Agent）、任务7 Agent分身（给谁用：客户/团队/自己，稀缺性自己>>团队>客户；「平等对话」是分身与助理的分界；好好起名记「很多年」—FalseMan→Twoman→Truwoman→Trumind前后300+名字，「驱动进步的就是我一直说不行，继续」；进阶美好作品想象三策略：增加萃取/增加哲学/增加矛盾，3小时训练；高阶四配（配记忆/文档/工具/角色）→9月迁Hermes接录音笔→10月底Y模型清洗资料成本体，7小时上下文微操+5.5小时超长程任务180+轮找到223篇S级文档，段位L0基本理解/L1通用助手/L2个人执行/L3辅助决策/L4超越决策，直接跳到L3-L4）、任务8 VibeCoding（三难：上手难/场景难/技术难卡住99%的人；本质=基于产品和代码解决问题的范式，重点在「一类问题」；三种解法：人工执行/LLM思维/代码思维，人做一遍→AI帮一次→系统反复做；纯新24小时内一句话做番茄钟并「做语文题」；0→1一小时、1→10需50-100小时；培养路径做→懂→读+「授人以鱼不如授人以渔：给地图给路线给武器」；四种开发范式直接做/计划/里程碑/蓝图施工，「不是越右越高级而是项目越复杂越需要结构化推进」；高阶用文档/多借用/多大胆，半年约100个项目）、任务9 AI工作台（三大战略级基本功：口喷/上下文微操/工作台搭建；案例：音乐工作台「该我判断的我判断该它执行的它执行」、拉片工作台、技能工作台、配图工作台五设计师同一份设计宪法+五千张素材库→资源库/工作库/交付库三统一；原理：不再试图在脑内融会贯通→建文档做「案例大爆炸」→基本框架，图内一句话定义「把易逝对话变成有资产、有上下文、有闭环的最小生产系统」「聊天工具消耗注意力，工作台积累生产资料」；五天改造DSH提50+假设，建模工作台=工作流+Skill+数据系统+自动化，「保证30争50」假设清单；上手核心原则=一个小的具体的稳定的任务循环；设想DSH成2B自部署工作台主流阵地+MagicDock四Feature统一启动台/服务维护/Agent加强/定时任务；作者标注保密的70%标准化+30%个性化）、任务10 个人网站（唯一对外收口，练最后一公里：体验打磨/安全配置/准备部署；三档练手题）、收尾「先在演习场里流血，别在真实战场上流血」。同时清理上半场旧正文里的界面噪音行（评论数/音频时间戳8行）。核心洞察：**下排五关是上排五关的"产品化"——角色、分身、工具、工作台、网站都是把整理好的自己（双三角）与整理好的上下文（知识库）封装成可复用资产；十关共同的落点是「把易逝对话变成最小生产系统」**。更新 `index.md`（条目描述改为全十关，页数不变 201）。confidence: high。
  关联 [[yitang-scene-star-model]]、[[yitang-partner-encapsulation]]、[[yitang-skill-encapsulation]]、[[yitang-dual-triangle]]、[[yitang-y-model]]、[[yitang-voice-prompting]]、[[yitang-organization-as-product]]、[[deepseek-harness]]、[[agentspace]]、[[linger]]、[[adapted-6plus1-rss-obsidian-kb]]

- 2026-11-01: 新增 `concepts/yitang-truman-ten-ai-tasks.md` + `raw/yitang/Truman十大AI任务-原文整理.md` — 揭秘直播：Truman的十大AI任务·上半场（案例开放麦非正课，Truman 以"AI实践者"身份讲任务1-5实操案例）。来源：一堂飞书 wiki（harness.js 抓取 yitanger.feishu.cn/wiki/Qqwjw4EPpi6IC6kQo8FcZLuZnzf，11913字，一次通过 validate）。覆盖：官方任务书初衷（很多同学没"感受过第一次的爽"、基本功差距拉大缺共识框架→官方做演习场，基础版/挑战版两层）、入门标志三字诀「回不去」（习惯后退回旧方式效率大跌=任务把你击穿了）、任务1场景梳理（缺少场景是AI落地根本原因；三维度：业务/能力/未来出发；十一假期学工作台→灵感闪现30-50场景→基于DSH三层解耦Dock插件+元WorkSpace+工作台数据；灵感闪现文档必须人写AI只辅助；OneLifeTree让AI巡查5min好过头脑空空）、任务2搓Partner（定义=基于LLM直接对话的系统提示词封装，优简单快省Token易心流/缺工具动手Agent循环；磨课搭子三年演进：2024-25 Gemini直接聊不稳定ROI低→2026.3完整Agent团队慢且协同糟糕→2026.4"角度清奇"提示词（课件丢了帮我还原评估）20min封装课程展开专家；技术顾问50 Session、RAG友好数据包Partner六七百字、顶级代笔先发千赞文章训练写作DNA再测试干活；结论日常20-30%任务直接和YAI/DeepSeek快问快答，Agent动辄几分钟太拖沓）、任务3封装Skill（baolun：业务现场封装的技能90%好用vs公开技能99%难用-边界不清/过度营销/工程化弱；DeepDebug：龙虾IM转圈Bug一晚→给AI上课假设思维（全面巡查提假设→找关键假设→回归历史只调研→验证后MVP）10分钟解决→趁热封装，半年30+疑难杂症把直觉黑盒变科学推理白盒；全量复盘技能一句话10分钟出一两万字资产文档（堂三角设计过程可复刻）+DesignTaste/BetterGraph/GPT-Image/BetterFork；Better-Skill五步法：快速认识（Claude官方skill-creator元技能第一）→AI翻译解读（Trae+Antigravity双开，保持执行100%有效的翻译本质是AI编程工具）→自建最佳实践（先萃取再二次合并萃取，显著优于基于原始案例直接建模）→逐步打磨（每环节2-5轮"不够好"）→交叉验证；7天17个技能S级占1/3、技能中心工作台7台设备×Codex/Hermes/dsh/ClaudeCode共享技能库；技能=苦练基本功式长期复利）、任务4双三角三阶段（很有道理→动手实操（A3画布拉满填、3小时手搓百万短视频访谈操盘手视频）→肌肉记忆（认真填10-20个后融入决策习惯"不必一定填"，条件反射看出缺审美缺数据；高手营拉满1-3次完全回不去））、任务5 AI知识库（范式转变：Obsidian就没打算让人用是给AI用的→把Agent当员工Obsidian当协作知识库；减少传纸条模式尽早进入共享上下文模式、降Session依赖增资产化文档；三问题推导：里程碑模型+上下文+拆解→新词「上下文微操」=刻意练习以文档为驱动/严格编号为顺序/清单体笔记为逻辑的工作框架精准管理AI推理提升复杂项目质量上限；编号文档树案例00顶层→11画像12原则合并10→20-25数据包→31历史参考+32想象合并30→41-46打磨合并40→00-50合并70.Partner提示词→90全量复盘；四关键词：文档为驱动全程只看评审文档/严格编号总分逻辑/清单体命名支持扫读百万字人脑可管理/刻意练习；里程碑间有依赖谨慎串行不跳步避免回退、里程碑内部无依赖拉满多线程多口喷并行；展望原生知识管理工具（多Agent自托管、AI自动分配路由整理）+WriteLess Pro Max（Agent为中心，人是Leader只评估不动手改一个字）+Better-Notes（给方法/给模型/做调研/提假设10几轮教会AI清单体，OneLifeTree一半文档Agent自动做）+技能全家桶Better-Graph/BetterPK/BetterWord/Feishu2Slide/BetterActor/BetterDirector/BetterFeedback/MagicDock待开源验证送出）、One More Thing：Trumind《回不去》体育场摇滚歌词即十大任务通关叙事（拆场景→Partner→Skill→双三角→建库→助理→分身→VibeCoding→工作台→网站；点题"AI我以为是一堵墙原来是一座天梯爬上去就再也回不去"）。核心洞察：**入门的唯一标志是"回不去"；上下文微操（里程碑模型×上下文×拆解）把 Obsidian 从笔记工具升级为多 Agent 项目的推理管理操作系统——文档为驱动、严格编号、清单体逻辑、里程碑串行内部并行**。更新 `index.md`（+1 concept、+1 raw、页数 166→167）。confidence: high。
  关联 [[yitang-scene-star-model]]、[[yitang-partner-encapsulation]]、[[yitang-skill-encapsulation]]、[[yitang-dual-triangle]]、[[adapted-6plus1-rss-obsidian-kb]]、[[cross-app-ai-knowledge-base]]、[[obsidian-multi-agent-consensus]]、[[deepseek-harness]]、[[yitang-ai-10x-flywheel]]、[[yitang-y-model]]

- 2026-10-25: 新增 `concepts/skill-encapsulation-compass-junlong.md` + `raw/yitang/skill-encapsulation-ama-junlong-原文整理.md` — 俊隆·Skill技能封装案例分享×AMA（AI大航海特别分享，即此前Live262课程预告中的代俊隆专场文档版；讲者背景：北京书言短剧商业公司创始人/一堂天津学习中心主理人/五家短剧公司/影视七年）。来源：一堂飞书 wiki（harness.js 抓取 yitanger.feishu.cn/wiki/FIbSwc8h0ivBD6kdCLxcufGCnM5，18630字，一次通过 validate）。覆盖：把课前二十多个真实卡点缝进「做Skill五关」（该不该封→怎么封对→装在哪里→怎么不翻车→自用到团队用）、AI时代三层人模型（1用AI·一次对话换一次结果/2调AI·长提示词工作流但本事还在脑子里-招投标病例11步700字提示词休假两周同事跑出垃圾因4步现场判断没写下来「说不出来的那部分恰是最值钱的」/3造AI能力·三个测试标志：别人能用/不在场也干活/自己会变好；小张练问vs小李练装）、Skill本质（文件夹+SKILL.md上岗手册）与三个误会（非长提示词-点菜vs菜谱加火候/非知识库存料/非聊天机器人要能交付）、封装灵魂三化（隐性经验显性化-老师傅三信号并行判断/显性知识结构化-原则流程清单正反例四件套/结构能力资产化）、三道闸门（TEV三必要条件：可复述Tell/可判定Evaluate/边界可写Valid；岗位五层-越创意越不能整体封封的是规范流程层，病例求职三件套80分初稿+标三处必拍板/写书封风格一致性不封思想原创/案例搜索让它当侦察兵+知识别塞指令+盲选验证垂直家当；五维P分：频率耗时省事/标准化好封/错误代价知识密度值钱，供应链发运计划半稳定任务标准答案分层切-能数的交脚本/结构相似交skill/担责判断留给人「机器归机器AI归AIAI人人归人谁越界谁出问题」）、五层封装罗盘（定义触发公式/梳理任务-口播录全过程挖出天经地义默认动作/提炼经验四抓手-判断标准决策规则正反案例坑位预警/配置能力/设定边界-适用能力责任三边界「边界不是缺陷是专业的体现」）、装在哪里三分工（提示词=制度短稳在场/数据包=档案室用时才翻/脚本=不会出错的机器；全塞提示词两死因：注意力稀释50条便签+重复加载浪费）、压轴镢头之问（封装不产生新认知只放大固化已有认知-镢头装涡轮vs拖拉机；创建者认知天花板=Skill真实天花板；三条反固化：封判断方法不封结论/保留人override/定期退休重审范式审计）、老手两进路（新手先建审美四把尺子：边界清/知识写出来/有分层/结果稳；老手能力工厂三件事：能力地图-20个skill8个是变体/进化机制-评测集版本号错题本月度回流/协同生产线-交付解决方案；金句「会封装AI的人淘汰只会用AI的人-你手艺本来可以不止值这点钱」）、AMA精华（录音流水线四段架构只有一段封知识/产出不稳定三根因-输入标准化+master-profile事实唯一来源标【待你确认】+输出契约断言自检/AI稿五个红旗-正确的废话模板感案例二手化观点安全开头结尾套路化+先建评测rubric七维盲评ABC/FDE验证甲方好用-现场跑新题访谈三类人含已弃用问两个时间点+复用价值公式+场景树四长法/纯小白金标准库+判据化/标准化工艺不封创作-怎么做标准化为什么显性化选哪个留给人/回归退化三因与回归测试清单三步-只准修一题改完全量重跑老题退化即回退）。核心洞察：**封装的上游是"该不该封"（TEV资格线）而非"怎么封"，下游是"反固化"（封方法不封结论+人保留override+定期重审）——创建者的认知天花板就是Skill的天花板**。更新 `index.md`（+1 concept、+1 raw、页数 165→166）。confidence: high。
  关联 [[yitang-skill-encapsulation]]、[[skill-architect-methodology]]、[[yitang-partner-encapsulation]]、[[experience-extraction-agent]]、[[humanizer-skill]]

- 2026-10-25: 新增 `concepts/yitang-scene-star-model.md` + `raw/yitang/AI场景第一课-原文整理.md` — 一堂AI场景第一课（Live262，Truman，"一堂双三角"系列第一节必修课时隔一年重讲升级）。来源：一堂飞书 fs-doc（harness.js 抓取，33546字，一次通过 validate）。覆盖：核心诊断「AI学习慢不卡工具不卡审美，而是场景太少」与工具优先→场景优先切换（假设思维管理场景）、场景STAR模型推导（两轴：个人×组织、下限×上限→S探索/T变革/A提速/R落地四象限，MECE收录各种规模场景）、结构解读（下面可复盘上面是设想、OPC的ST/AR不分家、大项目四象限都算-YAI/Partner四视角、四种独立驱动飞轮：A敏感/S想象/R算账/T攒牌、进步方向A起点→T终点按ASRT/ARST、平衡警告停下限内卷失去未来空谈上限幻觉失去根基）、四象限详解（A提速·AI是实习生：无法回退为判断标准，案例徐里影刀RPA抢工位/段伏欢小红书日报飞书卡片/魏霞TRAE写Python批量下两年销售明细/智钊外卖CLI随机选菜自动下单/二月Chrome插件一键建2000私董会文档一周变3-4小时/Truman全屏粒子闪光插件+深夜工作镜子；S探索·AI是合伙人：拉高长板满足兴奋点，案例明哥AI远程工程师修跑步机E1传感器+碳刷/方土AI辅助全流程处理交通事故/李春雷11位三国谋士人格化决策助手三件套+灵魂文件+历史证据库/木东纯理科生12周35章7万字非虚构初稿双三角六轮螺旋+人生红点洞察/Truman模拟乙方提案10-30万设计流程两次会定稿；R落地·AI是新员工：第一黄金场景「足够小足够真实」+三关（带业务目标/剥离到-2~-5层小场景-通用爆款Agent→灵感激发师、合同审核→某类合同事实校对、逐字稿省50-80%/ROI减法）、场景评估画布V0.1价值4维（价值差异/复现频率/规模卡点/核心能力）×成本4维（容错/流程/决策/数据）1-10分对抗打分、两个翻车角B1容错性与B4数据可行性AI数据闭环，案例外卖备注分类分发/消防检测AI接手录入省30-50%/制造业报价老板从找变审每周10-20单天然迭代/贺雷经营分析会三特点改造；T变革·AI是大牌胜负手：一号位工程，R换轮胎T造新飞机，10倍质变心法，案例文兜AI写标书葛佳音AI+行业知识库（10万方案100万资料）+工程能力组合拳一年千万级营收三档定价与组织重塑/一堂YAI·WriteLess·Workspace-Creator·OneLifeTree/徐剑数据→标签→本体攒牌）、三套落地文档（灵感闪现-人写AI辅助/大胆设想-口喷存创意资产FlowMax等5项目来源/场景评估画布）、「场景之于AI如需求之于五步法」金句、一堂闯关任务集官宣（10阶段基础版/挑战版）。注：原文末尾快速回顾段"组织下限T/组织上限R"为口误，概念页按模型本义（R=组织下限算账、T=组织上限攒牌）整理。核心洞察：**场景发现能力是可以用框架系统化训练的——先用STAR把混乱的场景想法各就各位，再用三套文档把随机灵感变成可计划、可沉淀、可迭代的场景工作体系**。更新 `index.md`（+1 concept、+1 raw、页数 164→165）；`concepts/yitang-dual-triangle.md` Wikilinks 补充场景角指向本课（bump updated）。confidence: high。
  关联 [[yitang-dual-triangle]]、[[yitang-ai-data-first-lesson]]、[[roi-decision-framework]]、[[yitang-ai-10x-flywheel]]、[[yitang-skill-encapsulation]]

- 2026-10-18: 新增 `concepts/yitang-mayi-ama-ai-hardware.md` + `raw/yitang/马易-Uppi-AI语音键盘开源分享-原文整理.md` — 马易（一堂）·Uppi AI 语音键盘开源分享&AMA。来源：飞书 wiki（harness.js 抓取 yitanger.feishu.cn/wiki/DPDzwdWMliMnQKkbprzcbCzLn9b，18927字一次通过）。覆盖：产品故事线（不在规划清单内、社群用户投喂需求点燃立项「不是我们猜用户想要什么，是用户把需求直接送到我们面前」、严重低估开发难度）、硬件三阶段模型（技术开发→工程开发→量产生产，后两段软件没有）、低成本原型验证（翻译笔+猛犸麦克风几百块规避20万试错成本，启发自海外Typeless）、四大核心痛点（办公室收音质量/语音隐私-蛋蛋Vibe Coding案例/快捷键打断思路-微信输入法长按左键印证/长提示词时代300-500字输入效率成瓶颈）、工程师从抵触到爱不释手、第一手成本账（1000台摊销90元/台：模具30+模具料3+电子料30+包装5+运费7+货损15，起做9万且未计人工，运费货损起初都忘了算）、AMA六方向（①值不值得做：调研不分软硬件ICM/SOM/TM照做+成本五块论BOM/研发/试错/生产运营/风险「订单来了产品没了，产品在那儿却没有订单」+华强北抄版模型「量不够不抄你」只抄有现成IC方案的通用爆品大疆Pocket抄不出+深圳科创学院三档位华强北/小米/大疆+碰一碰vs扫一碰3步vs8步差5步吃10%市场「不要形容词要数字」②怎么做：ESP32开发板验证50元量产找方案商+开发费行情二开10万全开30-100万+开模三档硅胶模300-500/快模/钢模3-5万+硬件加一个按键=重做+周期benchmark贴牌3月IC组装6月改方案3-6月+工程化团队三件套研发/生产/售后2%备库+软件Claude硬件Trae+需求管理把AI当人③怎么验证有人买：电商挂图MVP死一个店很正常+愿不愿用要模拟数据+硬件瀑布式非敏捷④怎么找人：良率vs市场窗口=ROI问题「赚钱才是最终目标」⑤怎么卖：先需求后方案反流程多花100万+一堂五法+Uppi单元经济定价299渠道成交259微信小店100扣2京东扣20-30%+四类渠道区分+代理商是放大器不是起点⑥其他：国内3C海外每国认证2-10万+失败案例压感手写屏/银行理财大平板）。核心洞察：**硬件护城河不在技术在工程化与风险账，BOM只是账单第一页；验证动作与软件完全同构，唯一新增的刹车片是先小成本原型再开模；产品洞察的硬基本功是把「更方便」翻译成步数/百分比/金额**。更新 `index.md`（+1 concept、+1 raw、页数 163→164）。confidence: high。
  关联 [[yitang-business-formula]]、[[roi-decision-framework]]、[[user-pain-points]]、[[yitang-voice-prompting]]、[[make-indie-maker-blueprint]]

- 2026-10-11: 新增 `concepts/yitang-partner-encapsulation.md` + `raw/yitang/封装一个Partner-官方任务包02-原文整理.md` — 一堂2026 AI大航海·官方任务包02：封装一个 Partner（系统提示词），任务包01（Skill）的姊妹篇。来源：飞书 wiki（harness.js 抓取，10882字，一次通过）。覆盖：任务定位（把角色、方法、资料、判断标准封装进可反复召唤的 AI Partner，「封装=把过去的经验抽离出来变成未来可复用的能力，先把一次对话做成有效解法，再把有效解法固化」）、三要素框架（场景/解法/触点，触点=YAI 自建 Partner 或工具固定系统指令入口）、TCPR 角色分类（T教学型/C咨询型/P实践型/R研究型，先写清主要角色）、六阶段方法论（①明确场景设定角色边界：发散3-10想法→减法、身份卡（名称/TCPR/用户/内核/边界/交付标准）、一句话定义公式；②草稿版双三角：六角按直觉填3-10关键词；③充分准备打磨：「充分做加法专业做减法」3-10→10-30要素，三个角度=提升审美（标杆案例）/找数据包（必备数据源+AI能力）/梳理里程碑（验证点+风险）；④充分版双三角：六角各Top3+最优先5件事+最先验证的关键假设；⑤跑通一次封装V1：只固化已验证有效的规则，V1五要素（角色边界/必需资料/已验证步骤+确认节点/异常处理/输出格式+调用示例）；⑥固定入口换任务复盘：新对话+同类新材料看能否离开原对话独立工作，改一处再试一次，复盘哪些双三角要素真正有用+Before→After对比）、诚实标准（「没有新任务调用标注待复用验证，不要把生成提示词当作闭环完成」）、与任务包01对照表（Skill封装动作方法 vs Partner封装角色协作，六类规则 vs 双三角准备，共享纪律=经验必须来自真实跑过被纠正的过程+三类测试验收）、案例库精华（给Partner设计反驳追问机制/冉鹏JSON行为宪章把固定规则与会话状态分开防长聊忘流程/李守彬先纯提示词再按卡点加流程/莉用评分检验质量标准）。核心洞察：**技能解决「这件事怎么做对」，伙伴解决「这类事谁来陪我做」；Partner=系统提示词+数据包+固定入口的三件套，确认节点和异常处理是必备件**。更新 `index.md`（+1 concept、+1 raw、页数 162→163）。confidence: high。
  关联 [[yitang-skill-encapsulation]]、[[yitang-dual-triangle]]、[[yitang-voice-prompting]]、[[skill-architect-methodology]]、[[yitang-ai-10x-flywheel]]

- 2026-10-11: 新增 `concepts/yitang-skill-encapsulation.md` + `raw/yitang/封装第一个好用的Skill-官方任务包01-原文整理.md` — 一堂2026 AI大航海·官方任务包01：封装第一个「非常好用」的 Skill（技能 for Agent）。来源：飞书 wiki（harness.js 抓取，10072字，cookie 自动续期一次通过）。覆盖：任务定位（把经常重复做、已有经验的动作封装成可调用的 Skill/标准指令，「经验不只存在脑子里，也可以成为 AI 的能力」，OPT 一人团队能力资产第一步）、大白话三件事（找值得反复做的事→做好一遍写方法→换份材料再用一次）、五阶段方法论（①明确场景与目标：场景清单/选题四判据/一句话目标公式「当谁遇到场景时，使用输入，按方法，产出结果」；②先把一次任务做好 V0：记录 AI 第一版哪里不对+纠正过程+可复用提醒，完成标志=能对照原材料解释为什么合格；③提炼六类规则：场景/输入/步骤/标准含正反例/边界/输出，每条注明来源、不把人名日期写成固定规则；④封装 V1：原生 Skill 或完整标准指令二选一，正文=六类规则+调用示例，「保存了文件≠工具已加载」；⑤换材料验证：新对话重新调用，三类测试=正常任务/信息不足/边界任务，一次只改一类问题，失败案例复测+正常回测+新输入三重复测，没问题保留 V1 不硬凑修改）、三个诚实完成标准（能解释为什么选场景/讲清自己的方法/新对话新材料调用成功，「不把生成了一段提示词当作完成」）、案例库推荐路线（半肥猫九阶段 SOP 全局+许晋诚选题/钟甜月严振营拆步骤/李囧囧证据闭环/Vikki 控制变量/贾老师五层结构）。核心洞察：**封装 Skill 本质上不是把提示词写长，而是把判断讲清；六类规则+三类测试是这个判断力的最小完整骨架**。更新 `index.md`（+1 concept、+1 raw、页数 161→162）。confidence: high。
  关联 [[skill-architect-methodology]]、[[diary-to-book-skill]]、[[kecheng-to-ai-tool]]、[[experience-extraction-agent]]、[[yitang-ai-10x-flywheel]]

- 2026-10-07: 新增 `concepts/yitang-y-model.md` + `raw/yitang/重新理解科学理念-原文整理.md` — 一堂Y模型·重新理解科学理念（Y模型实操行动营第一轮共学，Truman，"150节课最底层的必修课，没有之一"）。来源：一堂飞书 fs-doc（harness.js 抓取，34836字，一次通过 validate）。覆盖：三类科学素养缺失现象（专家不自信/创业者素养缺失/管理者语境缺失）、60-100分五段位课程结构、X型vsY型三案例（时间管理：时间精力×事情×匹配三模型+双峰哲学AB工作+一年30-50个假设含通勤50min六测；短视频获客：外包/运营/临摹三败ROI 0.3-0.6→四大模型每周迭代一季度5选题跑通付费用户翻4倍；起名字：建框架三目标维×四评价维→六轮加法200+→四轮减法(内部筛选/商标/加权投票/仿真)→落地）、Y模型四步推理（核心=相信并追求客观因果规律"圣人畏因凡人畏果"；进步=理论+事实两叉（参考《实践论》）；姿势=知行合一/实事求是/解放思想最小集；能力=定性定量/科学类比/假设驱动/提炼建模；下半客观规律快速入门、上半进化方式无限进步）、80分三大追求（知行合一"500万字知识库没有500字能用"入门标志=框架性认知树干；相信理论=理解边界科学类比+建模五件套深度复盘<深度思考<模型武器库<辩证讨论<爆炸式研究；相信事实=最佳实践+定量阶梯+假设驱动"从推翻老板权威到证明事实"+实践是检验真理的唯一标准）、90分修炼（Y模型边界四词"希望未来/真实世界/持续/成事儿"；纯经验派/纯理论派/纯测试派正视短板；22张红蓝卡11对一一对应Y模型节点，灵感来自教员主义清单+对抗演习）、100分唯一道路（三层挖掘经验→常识→方法论→本质→科学素养层；一堂使命"把创业打造成学科，提升中国创业者整体上限和下限"；金句"你脚下的道路就是科学"）。核心洞察：**Y模型是"1节顶100节"的母模型——一堂全部课程都是它的推演；模糊的认知→随机的结果，人和人的差距就在那20分的确定性**。更新 `index.md`（+1 concept、+1 raw、页数 160→161）。confidence: high。
  关联 [[yitang-dual-triangle]]、[[yitang-advanced-modeling]]、[[yitang-business-formula]]、[[yitang-cd-loop]]、[[yitang-ai-10x-flywheel]]、[[roi-decision-framework]]

- 2026-09-19: 更新 `concepts/yitang-ai-10x-flywheel.md`（下半场P2并入，升级为全课单页）+ 扩充 `raw/yitang/26秋马-AI十倍速成长-原文整理.md`（追加P2，61483字，总128408字）。来源：一堂飞书 fs-doc 文稿P2（harness.js 抓取，一次通过 validate）。新增覆盖：第三赛段复利打造期「形成复利」（三种复利：数据/Agent/团队；天末个人AIOS——「平行宇宙的天末」核心文档+50T知识库接入Obsidian+12小时长程任务+红蓝军对抗，2-3项目累垮→7-8项目从容并拿下文旅项目；半肥猫数字员工工作台——三类知识卡（结构/皮肤/规则）+OKF统一格式磨29个标签+Skill工程化回归测试+VOC一行业一晚磨9个再批量，0.75³≈0.42 vs 0.95³≈0.86复利数学；贺雷智能原生组织——一号位工程（董事长助理Agent制造AHA）+经营分析会AI原生四步改造+研发部文献→报告→证据卡+Gate化立项（人做最终决策）+市场部20万PPT→2000块，「不是AI不行是我没用对」）；第四赛段跨界迁移期「跨界迁移」（杨晓光AI for Science——七动作快速入门法+RAG失效换关系型数据库+拆Manus/龙虾/Hermes解决Agent执行链，7万篇论文预估2年→1个多月，HICOOL特别奖，本体论引擎实体-关系-状态-动作迁移166万篇验证；花辣子米工业AI——玻璃缺陷光路物理仿真50万张图、样片当尺子、百条产线经验回流漏报≈0，切割/钢化炉/光缆三迁移，「让昂贵的错误先发生在虚拟世界」；一堂Y模型×双三角——Y模型给科学工作姿势、双三角给因果关系，科学做课5年200门课300-400假设，目标是「赛道里规律学习最快的公司」）；冲刺赛段（四阶段小抄=定位地图不揠苗助长、底层逻辑=双三角动态循环人强→AI学会/AI强→倒逼人、心态「悲观的乐观主义者」）。核心洞察：**复利的本质是把只在自己脑子里的判断写下来（标签字段/证据卡/知识卡片都是被AI找不到逼出来的显性化）；迁移的本质是挖到确定性带着确定性解题（跨界的不是领域知识而是解题框架）**。更新 `index.md`（条目描述改为全篇，页数不变 160）。confidence: high。
  关联 [[yitang-dual-triangle]]、[[yitang-voice-prompting]]、[[yitang-ai-data-first-lesson]]、[[adapted-6plus1-rss-obsidian-kb]]、[[yitang-organization-as-product]]、[[yitang-cd-loop]]、[[kecheng-to-ai-tool]]、[[experience-extraction-agent]]

- 2026-09-19: 新增 `concepts/yitang-ai-10x-flywheel.md` + `raw/yitang/26秋马-AI十倍速成长-原文整理.md` — 26秋马：AI十倍速成长上半场（一堂第12届马拉松年度必修课，Truman）。来源：一堂飞书 fs-doc（harness.js Playwright 抓取，66925字，一次通过 validate）。覆盖：Truman 自己的四阶段进化（追工具空虚→PBL项目失败→双三角体系入门→构建飞轮）、核心框架 AI十倍速飞轮四赛段×四飞轮（启动期信心飞轮「争取爽一次」/加速期结果飞轮「人和AI互相加强」/复利期复利飞轮/迁移期跨界飞轮，卡点根源=阶段与飞轮错配）、合成案例Leo（负向循环→一年10倍提效→AIBP负责人）、第一赛段五个0-1案例（温童凯驾校校长截图问AI+传话式编程做校园合伙人平台/张伟强体制内招商研判AI First习惯+1000份一页纸+Coze三层措施/蒋之之跨境电商最小场景×最小Feature从5000字提示词到售后工作台2小时→半小时/叶文彬射箭馆纯小白VibeCoding企业学习平台省10万/廖廖日企知识库机器人13分钟→5秒获一等奖防裁员）、第二赛段三个互相加强案例（砻沣教研新人半年成Partner第一人：数据包四要素+制作流程+状态机Feature+全量复盘提速/郁金星20年顾问人教AI三层交叉验证×AI教人四层分析，8天交付胖东来×医药供应链工作坊/劉衛AI第二大脑：Obsidian三层知识分类实事求是·解放思想·知行合一+四类知识链接反幻觉+北大产品力课2天评分9.9+无人机商业模式重构2个月→1周）、更多小案例（王飞麻将AI陪练/宋子军直播切片30→80分/徐文晶短剧剧本）、YAI产品演化路标（Partner→Feature Agent→数字员工）。核心洞察：**AI落地差距的本质是飞轮系统而非工具技巧；启动期靠信心循环（爽一次），加速期靠双向增强（AI替你完成任务是效率，AI帮你提升能力才是复利）；独家数据是人不可放弃的牌**。更新 `index.md`（+1 concept、+1 raw、页数 159→160）。confidence: high。
  关联 [[yitang-dual-triangle]]、[[yitang-voice-prompting]]、[[yitang-ai-data-first-lesson]]、[[adapted-6plus1-rss-obsidian-kb]]、[[yitang-cd-loop]]、[[kecheng-to-ai-tool]]、[[experience-extraction-agent]]

- 2026-08-23: 新增 `concepts/yitang-voice-prompting.md` + `raw/yitang/AI口喷必修课-原文整理.md` — 一堂AI口喷必修课（Live260，Truman）。来源：一堂飞书 fs-doc（harness.js Playwright 抓取，33633字，扫码续期 cookie）。覆盖：AI口喷定义（语音输入×AI协作的新人机交互范式，非输入法升级）、五大优势（启动快/信息全/速度快/能流淌/阻力低，口喷优先80-90%）、心法「把AI当人，把人当AI」、新手四大难与破法（错别字→不改直接发、没逻辑→上下文充沛度>>>行文严谨、怕骚扰→组织营造口喷氛围、不稳定→分段喷/流式/文档）、五次飞跃段位图 L1-L6（手敲→语音→被动→主动「九字诀定目标控节奏做纠偏」→简短→拉满「刻意练习1+4，更满/更快/更多线程三挑战」→单项→流淌「OPT+AI能闲人不能闲」→局部→跨界）、极限案例（6小时一晚带10个Codex Agent口喷做360内训课，顶层文档一口气3500字）、战略级基本功三条件（频率极高/全面拉动/练的人少）、口喷vs清单体笔记对比、配套口喷陪练官Partner与双三角画布。核心洞察：**口喷的本质是把人的隐性能力（心路历程/纠结/取舍）流式外化为AI可工作的上下文，是AI刻意练习的第一基本功**。更新 `index.md`（+1 concept、+1 raw、页数 158→159）。confidence: high。
  关联 [[yitang-dual-triangle]]、[[yitang-advanced-modeling]]、[[yitang-cd-loop]]、[[kecheng-to-ai-tool]]、[[yitang-ai-content-industrialization]]、[[skill-architect-methodology]]

- 2026-08-14: 新增 `entities/deepseek-harness.md` — DeepSeek AI 开源 agent harness（v0.1.0-rc.5，MIT）深度解析。来源：本机 ~/Projects/deepseek-harness 源码 + README + docs/architecture.md + packages/README + 子系统文档 + vendor/README + GitHub。覆盖：产品定位（一切皆插件，无特权核心，Cordis 插件框架驱动，Node/TS，Web GUI + headless CLI + Python SDK 三形态）、核心价值主张、整体架构（CLI → profile/bundle 分层 patch → Cordis Loader → ctx 服务仓库 → Agent Loop + Capability Seams → 事件日志持久化）、核心组件（core/session·system-prompt·tools·agent·agent-loop·scope + llm 双适配器）、能力族 seam（fs/shell/terminal/subprocess/code-runtime/sandbox/lsp/skill/web/subagent/workflow/jobs/e2b）、核心概念（Plugin/Context/capability seam/SessionEvent 日志/profile·bundle/turn·step/agent scope）、turn 数据流、持久化层（SessionEvent 追加日志 + SessionHeader + JSONL/SQLite 后端 + flush checkpoint + 崩溃恢复合成 interrupted turn，SESSION_FORMAT_VERSION=0）、项目结构（219 workspace 包 ~523K LOC TS + vendored Cordis 9 包 + python SDK + native Landlock）、技术栈、构建测试命令、9 大设计权衡（一切皆插件 vs 组合复杂度、vendored 框架 vs 同步成本、事件日志唯一事实源 vs 格式演进、seam 三角色、生成目录+双构建 face、dev preview 姿态、双 LLM 适配器、平台沙箱、patch 整行替换）、~30 模型可见工具、生态（dsh-plugin topic/Discord/ACP/JSON-RPC/MCP/hooks）。关键洞察：**一切皆插件 + capability seam 换 Provider 即换产品 + 事件日志"模型可见即已记录"不变式** 是 DeepSeek Harness 的核心设计哲学。更新 `index.md`（+1 entity，页数 155→156）。confidence: high。
  关联 [[kagent-agent-harness]]、[[acp-protocol]]、[[loop-engineering]]、[[ai-agent-ecosystem]]、[[claude-code-execution-security]]、[[temporal-durability-stability]]、[[deer-flow]]


- 2026-07-25: 新增 `entities/open-webui.md` — Open WebUI 开源自托管 AI 平台深度解析。来源：GitHub 官方仓库（open-webui/open-webui）+ README + 核心源码（backend/open_webui/、src/lib/）。覆盖：产品定位（可扩展、功能丰富、用户友好的自托管 AI 平台，主打完全离线运行）、核心能力（Ollama/OpenAI 兼容 API 多模型接入、自定义模型与 Agent、RAG、网络搜索、持久记忆、频道协作、日历与自动化、终端/代码执行、企业 RBAC/SSO/审计/OTel、多模态语音/图像）、整体架构（SvelteKit 前端 + FastAPI 后端 + SQLAlchemy async + Redis 可选 + SQLite/PostgreSQL）、核心模块（main.py/config.py/env.py 入口、30+ routers、models 数据层、utils 编排与工具、retrieval RAG、socket 实时层、tasks 任务管理、telemetry 可观测、access_control 权限）、RAG 与检索（9 种向量库、20+ 文档解析器、20+ 网络搜索源、hybrid search）、插件扩展（Functions/Tools/Skills/Pipelines/MCP/OpenAPI，数据库代码热加载 exec()）、安全模型（自托管单租户管理员可信、Tools=root、明确管理员行为不在漏洞范围）、生态项目（Open Terminal/Terminals/cptr/oikb/Desktop App）、技术栈与代码规模（v0.10.2，后端 ~235 文件/30k 行 router、前端 ~666 TS/Svelte 文件）。关键洞察：**「自托管优先」是架构假设、「模型统一层」是核心抽象、「数据库即配置中心」让运行时灵活、「插件=信任边界内的高自由度」** 是 Open WebUI 的核心设计哲学。更新 `index.md`（+1 entity，页数 153→154）。confidence: high。
  关联 [[ollama]]、[[lobechat-architecture]]、[[dify]]、[[flowise]]、[[mcp-protocol]]、[[a2a-protocol]]、[[langchain]]、[[firecrawl]]、[[browser-use]]、[[ai-workflow-landscape]]、[[ai-agent-ecosystem]]


- 2026-07-25: 新增 `entities/openworker.md` — OpenWorker 开源 AI 桌面协作者深度解析。来源：GitHub 官方仓库（andrewyng/openworker）+ README + 核心源码（coworker/、surfaces/gui/、tests/）。覆盖：产品定位（本地优先、完成品导向、模型中立的桌面 coworker）、核心能力（25+ 连接器 / Slack 提及 / 定时自动化 / 审批门控）、整体架构（Tauri+React 桌面壳 → FastAPI Python server → 文件/工具/模型三层）、核心组件（Code/Cowork/Chat/MyHelper/Ops 五 surface、TurnEngine 受控循环、PermissionEngine 五态权限、工具系统 catalog+连接器+MCP+skill、SQLite 记忆、SessionManager 控制中心、Scheduler 自动化与 Slack mention 路由）、安全设计（本地 token / Origin 门控 / workspace trust / 路径作用域 / SecretStore / MCP OAuth 交互授权）、技术栈、与 aisuite/Claude Code/agentspace/Multica 等的关系。关键洞察：**完成品优先 + 本地优先但连接器开放 + 人在环默认 + 模型中立** 是 OpenWorker 的核心设计哲学。更新 `index.md`（+1 entity，页数 152→153）。confidence: high。
  关联 [[aisuite]]、[[claude-code]]、[[browser-use]]、[[agentspace]]、[[multica]]、[[mcp-protocol]]、[[a2a-protocol]]


- 2026-07-23: 新增 `entities/slime.md` — slime 开源 LLM 后训练 RL 框架深度解析。来源：GitHub 官方仓库（THUDM/slime）+ README + 核心源码（slime/、slime_plugins/）+ docs。覆盖：产品定位（Megatron+SGLang+Ray 的 RL scaling 框架，GLM-4.5~5.2 官方训练基础设施）、核心能力（高性能训练 + 灵活数据生成）、整体架构（train.py/train_async.py driver → PlacementGroup/RayTrainGroup/RolloutManager → SGLang engines + DataSource）、核心组件（placement_group GPU 拓扑排序、RayTrainGroup async_train/update_weights、RolloutManager generate/eval/offload/check_weights/health monitor、sglang_rollout async generate、DataSource 抽象、base_types 数据生成契约、agent 模块 TurnRecord/MessageNode/TrajectoryManager 线性化为训练样本、4 种权重同步策略 tensor/distributed/disk/disk_delta）、数据流（同步/异步 rollout 执行序列）、Delta Weight Sync（disk-transport, xor+zstd+xxh3）、项目结构、技术栈、构建测试、设计权衡（单一 rollout 后端 vs 多后端抽象、引擎参数透传、显式数据流、统一路径不 fork 内核、delta 仅磁盘）。关键洞察：**SGLang-native 透传 + 统一 train/rollout/data-buffer 路径 + 显式 RL 数据流 + agentic TurnRecord→训练样本** 是 slime 的核心设计哲学。更新 `index.md`（+1 entity，页数 151→152）。confidence: high。
  关联 [[codegraph]]、[[graphify]]、[[context-mode]]、[[mlflow]]、[[zenml]]、[[langfuse]]、[[heuristic-learning]]、[[agno]]、[[ruflo]]


- 2026-07-22: 新增 `entities/scrapegraph.md` — ScrapeGraphAI 基于 LangChain 的 LLM 驱动爬虫流水线深度解析。来源：GitHub 官方仓库（ScrapeGraphAI/Scrapegraph-ai）+ 核心源码（scrapegraphai/graphs/、nodes/、docloaders/）。覆盖：产品定位（You Only Scrape Once，自然语言描述→自动爬虫流水线）、核心能力（SmartScraper/SearchGraph/SpeechGraph/OmniScraper/多模态/ScriptCreator/MultiGraph/Markdownify/Screenshot）、架构（AbstractGraph/BaseGraph 图执行引擎、节点模型、SmartScraperGraph 流水线 Fetch→Parse→GenerateAnswer、ChromiumLoader、LLM 集成、RAGNode、提示词模板、遥测）、关键实现（自然语言→结构化数据、schema 约束、搜索增强、多模态）、商业模式、与 Firecrawl/Crawl4AI/Browser-Use 对比。关键洞察：**LangChain Graph 节点模型 + 自然语言接口 + schema 约束输出** 是 ScrapeGraphAI 的鲜明特色。更新 `index.md`（+1 entity，页数 149→150）。confidence: high。
- 关联 [[firecrawl]]、[[crawl4ai]]、[[browser-use]]、[[jina-reader]]、[[web-data-api-comparison]]、[[llm-ready-data]]、[[ai-agent-ecosystem]]

- 2026-07-22: 新增 `entities/jina-reader.md` — Jina Reader 极简 URL→Markdown 服务深度解析。来源：GitHub 官方仓库（jina-ai/reader）+ 核心源码（src/api/crawler.ts、searcher.ts、services/）。覆盖：产品定位（Your LLMs deserve better input，r.jina.ai / s.jina.ai）、核心能力（Read URL→Markdown、Search、PDF/Office 解析、VLM、ReaderLM、Chunking、Preset）、架构（Koa HTTP/2 服务、tsyringe 依赖注入、civkit 框架、Crawl/Search 独立入口、抓取双引擎 Puppeteer/curl-impersonate、页面快照、Markify 自定义 Markdown 转换、搜索实现、CrawlerOptions 枚举、存储层、安全合规）、关键实现（极简 URL 前缀、ReaderLM、PDF/Office、Preset 预设）、商业模式、与竞品对比。关键洞察：**极简接口 + 双引擎 + 自研 ReaderLM + 无状态开源** 是 Jina Reader 的护城河。更新 `index.md`（+1 entity，页数 150→151）。confidence: high。
- 关联 [[firecrawl]]、[[crawl4ai]]、[[scrapegraph]]、[[browser-use]]、[[web-data-api-comparison]]、[[llm-ready-data]]、[[ai-agent-ecosystem]]

- 2026-07-22: 新增 `entities/crawl4ai.md` — Crawl4AI 开源 LLM 友好型 Web 爬虫框架深度解析。来源：GitHub 官方仓库（unclecode/crawl4ai）+ 核心源码（crawl4ai/ 目录）。覆盖：产品定位（可嵌入 Python 库 + Docker 服务）、核心能力（arun/arun_many/Deep Crawl/Markdown 生成/LLM 与 CSS/XPath 抽取/内容过滤/表格与 PDF 提取/Docker API/监控面板）、架构（配置驱动策略模式：BrowserConfig/CrawlerRunConfig/LLMConfig/SeedingConfig/ProxyConfig/DomainMapperConfig、AsyncCrawlerStrategy、ContentScrapingStrategy、ExtractionStrategy、MarkdownGenerationStrategy、ContentFilterStrategy、ChunkingStrategy、Dispatcher、DeepCrawlStrategy、CacheContext、DockerClient）、关键实现（策略模式、自适应调度、BFS/DFS/Best-First 深度爬取、DomainMapper 安全、Docker API 安全强化）、商业模式、与 Firecrawl 对比。关键洞察：**策略模式 + 配置驱动 + 安全默认** 是 Crawl4AI 的核心设计哲学。更新 `index.md`（+1 entity，页数 147→148）。confidence: high。
- 关联 [[firecrawl]]、[[browser-use]]、[[web-data-api-comparison]]、[[llm-ready-data]]、[[ai-agent-ecosystem]]

- 2026-07-22: 新增 `entities/browser-use.md` — Browser-Use 开源 AI 浏览器自动化 Agent 深度解析。来源：GitHub 官方仓库（browser-use/browser-use）+ 核心源码（browser_use/ 目录）。覆盖：产品定位（让网站对 AI Agent 可访问）、核心能力（自然语言任务/浏览器操作/多标签/截图/文件系统/结构化输出/裁判系统/消息压缩/Skills/MCP）、架构（Agent 主循环/事件驱动 BrowserSession/CDP/AX+DOM 双树/DomService/工具系统 Tools/MessageManager/系统提示词/Watchdog/裁判系统/变量复用/多模型封装）、关键实现（视觉模式、Flash 模式、Skills、MCP、遥测）、商业模式、与 Firecrawl/Crawl4AI 对比。关键洞察：**事件驱动浏览器 + 结构化动作输出 + 消息压缩 + 裁判系统** 是 Browser-Use  autonomy 的核心。更新 `index.md`（+1 entity，页数 148→149）。confidence: high。
- 关联 [[browser-use-architecture]]、[[browser-use-highlights]]、[[firecrawl]]、[[crawl4ai]]、[[web-data-api-comparison]]、[[ai-agent-ecosystem]]

- 2026-07-22: 新增 `entities/firecrawl.md` — Firecrawl 开源 Web 数据 API 深度解析。来源：GitHub 官方仓库（firecrawl/firecrawl）+ 核心源码（apps/api/src/）+ 官方文档。覆盖：产品定位（Web Context API）、核心能力（Search/Scrape/Crawl/Map/Batch/Interact/Agent/Extract）、Monorepo 架构（apps/api 主 API + 9 语言 SDK + 前端 + Playwright/Go/Rust 服务）、核心源码（controllers/routes/scraper/search/services/lib）、多引擎瀑布（x-twitter/wikipedia/index/fire-engine/playwright/fetch/document/pdf/exchange）、请求处理流水线（鉴权→威胁防护→robots→引擎→后处理→转换器）、HTML→Markdown 实现（Go 共享库 + Rust 辅助）、LLM 抽取与 Agent 架构、队列与 worker（BullMQ/NuQ）、搜索与 Crawl/Map 实现、自部署与 Cloud 分层。关键洞察：**多引擎瀑布 + LLM-ready 统一输出 + MCP/Skill/CLI 三层 Agent 接入** 是 Firecrawl 的核心护城河。更新 `index.md`（+1 entity，页数 144→145）。confidence: high。
- 关联 [[ai-workflow-landscape]]、[[browser-use-architecture]]、[[ai-agent-ecosystem]]、[[llm-ready-data]]

- 2026-07-22: 新增 `comparisons/web-data-api-comparison.md` — Web 数据 API 竞品对比。来源：GitHub API + README + 核心源码。覆盖：7 款产品（Firecrawl / Crawl4AI / ScrapeGraphAI / Jina Reader / Browser-Use / Apify+Crawlee / Browserless）分类、核心指标对比表、各产品详细优劣势、选型建议、对探真/国内项目的 5 条启示。更新 `index.md`（+1 comparison，页数 145→146）。confidence: high。
- 关联 [[firecrawl]]、[[browser-use-architecture]]、[[ai-workflow-landscape]]、[[ai-agent-ecosystem]]、[[truth-verification-competitors]]

- 2026-07-22: 新增 `concepts/ai-agent-ecosystem.md` — AI Agent 生态概览（stub）。定位 Agent 框架、编排平台、工具协议、能力层、基础设施五层结构。更新 `index.md`（+1 concept，页数 146→147）。confidence: medium。
- 关联 [[firecrawl]]、[[browser-use-architecture]]、[[a2a-protocol]]、[[mcp-native]]（待补充）

- 2026-07-22: 新增 `concepts/llm-ready-data.md` — LLM-ready 数据概念（stub）。定义 Markdown/JSON 结构化、token 友好、可追溯数据。更新 `index.md`（+1 concept）。confidence: medium。
- 关联 [[firecrawl]]、[[web-data-api-comparison]]

- 2026-07-13: 新增 `entities/caveman.md` — Caveman 项目深度调研（GitHub JuliusBrussee/caveman，88.9K⭐，v1.9.1，MIT）。覆盖：定位（面向 30+ AI 编码代理的"省 token"技能包，压缩代理"说"的内容而非"知道"的内容）、技术架构（提示词约束层 + Claude Code/Codex/Gemini hook 自动写 flag 文件开启 + 命令集 /caveman[级别]/commit/review/stats/compress + caveman-shrink MCP 中间件 + cavecrew-* 子代理 + lite/full/ultra/wenyan 六级 + 安装器 shim 收敛为单一 Node 脚本 bin/install.js 防双线漂移 issue#249）、指标（输出 token 平均 -65%，区间 22–87%，caveman-compress 记忆文件 -46% 输入）、隐私（零遥测零后端）、生态矩阵（caveman-code/cavemem/cavekit/cavegemma + skills 合集）。核心洞察：**提示词即产品、跨 harness 用原生扩展点分发、诚实营销建立信任**。更新 `index.md`（+1 entity、页数 140→141）。confidence: high。
- 关联 [[ecc]]、[[superpowers]]、[[context-mode]]、[[opensource-project-practices-from-caveman]]

- 2026-07-13: 新增 `concepts/opensource-project-practices-from-caveman.md` — 从 Caveman 学习开源分发与运营实践。覆盖：跨 harness 原生分发（Claude Code plugin marketplace / Gemini extension / npx skills registry / OpenClaw SOUL.md 注入，不发明新格式）、跨平台安装器（shell/ps1 退化为 shim，真逻辑单一 Node 脚本防漂移）、诚实营销（HONEST-NUMBERS.md + 可复现 benchmarks/evals，主动暴露整会话可能净负）、隐私即卖点（零遥测写进 SECURITY.md）、文档即治理（CLAUDE.md 维护者指南 + 完整治理文件）、生态矩阵（一个洞察拆多个独立可组合 repo + 合集）、赞助而非付费墙（GitHub Sponsors + Caveman 2 SaaS）。更新 `index.md`（+1 concept、页数 141→142）。confidence: high。
- 关联 [[caveman]]、[[opensource-project-practices-from-multica]]、[[opensource-project-practices-from-openhuman]]

- 2026-07-11: 新增 `concepts/yitang-ai-content-industrialization.md` + `raw/yitang/ai-content-industrialization-xixi-原文整理.md` — 熙熙（孙熙霁）·AI 内容工业化生产。来源：一堂飞书 Wiki（截图 + macOS Vision OCR，30935字，正文图片型渲染）。覆盖：借假修真（用小红书练 AI 内容工业化能力）、内容工业化定义（面对高度不确定的工作持续高质量交付）、六阶段演进（手工作坊→WorkBuddy 写稿 agent→接一堂知识库 YAI→Codex 进项目→多 partner 工位裂变→飞书多维表格选题-创作-复盘-回流闭环）、底层范式一堂双三角、三大核心方法论（焦糖布丁 JTBD 选题法/爆炸式研究建审美/审美六看+What-How-Why 分层）、写稿 8 步工作流、避雷清单。核心洞察：**内容工业化本质=批量消灭不确定性；工具升级≠系统升级，真正决定结果的因是双三角这个系统；把隐性判断显性化（蒸馏老手）才能工业化**。更新 `index.md`（+1 concept、+1 raw、页数 136→137）。
- 关联 [[yitang-dual-triangle]]、[[content-growth-loop]]、[[kecheng-to-ai-tool]]

- 2026-07-12: 新增 `concepts/superagent.md` — SuperAgent 长时域智能体架构（源自微信公众号「虾说AI实验室」文章：https://mp.weixin.qq.com/s/zzxzluJ5Jwop2Pp320Hi9w，字节 deer-flow 参考实现）。覆盖：普通 Agent 三大痛点（崩/忘/乱）、六大模块架构（SuperAgent 编排层 / 沙箱运行时 / 三层记忆 / 技能市场 / 工具注册中心 / 消息网关）、关键能力（长时域稳定+断点续传、沙箱隔离、持久记忆、子代理并行、多 LLM 兼容）、工作原理（任务拆解 DAG → 子代理并行 → 消息网关路由 → 三层记忆存储 → 汇总输出）、案例（全球 AI Agent 市场调研并生成 PPT）。核心洞察：**SuperAgent 用"全局调度+沙箱+持久记忆+子代理协作"替代人工拆任务与汇总，专攻小时级长时域任务；其架构与 [[a2a-protocol]] 多代理通信、[[multica-loop-agent]] 全闭环编排、[[openshell]] 沙箱隔离高度呼应**。更新 `index.md`（+1 concept、页数 137→138）。confidence: medium（文章数据如 Star 数为来源单方声称）。
- 关联 [[a2a-protocol]]、[[multica-loop-agent]]、[[agentic-rag]]、[[openshell]]、[[agent-sandbox]]、[[polos]]

- 2026-07-12: 新增 `entities/deer-flow.md` — DeerFlow（字节跳动开源 Super Agent Harness）源码级架构分析。来源：克隆本地仓库 `~/Projects/deer-flow`（2.0 分支，基于 `backend/docs/ARCHITECTURE.md` + `lead_agent/agent.py` + 模块目录实测）。覆盖：三层服务（Nginx 2026 统一入口 → LangGraph Server 2024 / Gateway API 8001 / Frontend 3000）、核心模块（lead_agent 编排 + 8+ Middleware 链 / 子代理 general_purpose+bash_agent 隔离并行 / Sandbox Local+Aio(Docker)+K8s provisioner / Skills 渐进加载 SKILL.md / Tools 三类聚合 / Model Factory 反射 / 长期记忆+ThreadState+Summarization / IM 渠道 Telegram·Slack·Feishu·WeCom / LangSmith+Langfuse Tracing）、技术栈（Python3.12+LangGraph+FastAPI / Next.js / Docker / 默认 127.0.0.1）。核心洞察：**对照微信营销文（虾说AI实验室）做纠偏——真实工程内核是 LangGraph 编排+Middleware 链+沙箱隔离+技能渐进加载，而非其渲染的"自研 DAG 调度 / 知识图谱记忆 / pub-sub 消息总线"，Star 数 74K 亦属未核实营销数字**；与 [[superagent]] 概念主干（编排/沙箱/记忆/子代理）一致但实现层需打折。更新 `index.md`（+1 entity、页数 138→139）；回链 [[superagent]]。confidence: high（基于真实源码）。
- 关联 [[superagent]]、[[a2a-protocol]]、[[multica-loop-agent]]、[[agentic-rag]]、[[openshell]]、[[agent-sandbox]]、[[polos]]

- 2026-07-12: 新增 `concepts/codex-ai-ppt-fangzhenyi.md` + `raw/yitang/codex-ai-ppt-fangzhenyi-原文整理.md` — 方振义(Lester)·用 Codex 做 PPT。来源：一堂飞书 Wiki（Playwright 抓取，21660字）。覆盖：两条 AI 做 PPT 路线对比（HTML 版 PPT=可调试工程 vs Image 版 PPT=设计海报）、HTML 版八步工作流（安装 guizang-ppt-skill→AI 读资料盘点→计划模式生成大纲→查看 index.html 初版→备份与风格变更→截图+注释逐页修改→严格16:9导出PDF/PPT→沉淀项目级 AGENTS.md）、Image 版六步工作流（项目目录→asset_inventory 盘点→Product Design 风格设计 ASCII 线框/风格样板/visual_style_guide→Image Gen 生图→批量生成→逐页修改）、关键原则（非覆盖式生成/每份Word对应1–2页/数据版式只放真实数据/来源注释/项目级而非全局 AGENTS.md）、浏览器验收清单（静态/视觉/交互）。核心洞察：**HTML 像可调试工程、Image 像一张海报，两者解决不同问题；用 AI 编程工具把"做 PPT 初稿"从手工排版变成可拆解可验收可沉淀的流程；最终回到一堂双三角——人类三角(审美/体系/创造力)决定质量上限，AI三角(场景/数据/基本功)决定执行下限**。更新 `index.md`（+1 concept、+1 raw、页数 139→140）。
- 关联 [[yitang-dual-triangle]]、[[kecheng-to-ai-tool]]、[[skill-architect-methodology]]、[[diary-to-book-skill]]

- 2026-07-02: 新增 `entities/opengeni.md` — Cloudgeni-ai OpenGeni 深度调研（源自 GitHub Cloudgeni-ai/opengeni + opengeni.ai + docs/architecture.md + agent/README.md）。覆盖：定位（自托管"托管 Agent 服务"/"The open agent runtime"，substrate 非 Agent）、架构（Hono API + Temporal 编排 + OpenAI Agents SDK Worker + Postgres/pgvector + NATS 实时总线 + MinIO/S3/Azure/GCS + 独立 Rust Connected Machine workspace）、七大 load-bearing 设计不变式（Postgres 真相源/NATS 只扇出、token 流不进 Temporal history、turn 不可重试 activity 重配上限3、无运行时长上限按症状约束、三内存存储三职责、workspace 边界+强制 RLS+三访问模式、contracts 包为 wire 真相源）、核心差异化卖点 Connected Machine（自带机与云沙箱对等一等公民、dial-out 不投凭证、minisign+sha256 双验自更新 Rust agent）、monorepo 结构（apps api/worker/web + packages contracts/db/core/sdk/events/config/deployment/react/agent-proto）、能力目录（packs+MCP Registry 发现+加密凭据头）、部署（Helm+三云 Terraform+preflight）。与 [[polos]] 做了逐维对比（OpenGeni 借力 Temporal/OpenAI SDK、工程成熟度更高、自带机/多租户/计费齐全）。
- 关联 [[polos]]、[[temporal]]、[[temporal-durability-stability]]、[[openshell]]、[[agent-sandbox]]、[[langfuse]]、[[ai-workflow-deep-comparison]]、[[langchain]]、[[crew-ai]]、[[dagster]]

- 2026-07-02: 新增 `entities/polos.md` — Polos 开源 AI Agent 持久化执行运行时深度调研（源自 GitHub polos-dev/polos + polos.dev/docs + 作者 Neha Deodhar LinkedIn 文章）。覆盖：项目定位（"给 Agent 用的 Temporal"，把 durable execution 专为 LLM 场景优化）、核心痛点（LLM 调用昂贵不可重入/长时任务易中断/危险操作缺沙箱审批/触发零散/可观测靠 grep）、Orchestrator-Worker 架构（Rust+Postgres / Py/TS SDK，与 Temporal 同构）、六大支柱（沙箱内置工具/持久化+Prompt 缓存 60-80%省钱/HITL 多渠道审批/Webhook+Cron+Slack 触发器/OTel 全链路/Bring Your Stack 含 LangGraph CrewAI Mastra）、编程模型（No DAGs，普通代码）、CLI 体验、与 Temporal/LangGraph/Dagster/Dify 等的交叉地带定位图、设计取舍表、适用场景。强调"已完成的 LLM 调用永不重跑、不付两次钱"的核心价值。
- 关联 [[temporal]]、[[temporal-durability-stability]]、[[openshell]]、[[agent-sandbox]]、[[langfuse]]、[[ai-workflow-deep-comparison]]、[[langchain]]、[[crew-ai]]、[[dagster]]

- 2026-06-30: 新增 `concepts/claude-code-execution-security.md` — Claude Code 代码执行安全机制深度研究（源自 ~/Projects/claw-code Rust 复刻源码 + Anthropic 官方文档）。覆盖：四层纵深防御架构（权限策略闸门→命令静态校验→OS 沙箱包装→执行时护栏）、PermissionMode 五态与 allow/deny/ask 规则评估顺序、bash_validation 四步 pipeline（模式/sed/破坏性/路径校验 + sudo/env 穿透）、Linux unshare 命名空间沙箱（user/mount/net/pid 隔离 + filesystemMode + SandboxStatus 可观测性）、执行护栏（超时智能分类 test.hung + stdin null + 16KB UTF-8 安全截断）、各层协同的纵深防御价值表、与真实 Claude Code 差异、与 OpenShell/agent-sandbox 隔离技术对比。含质量警示（claw-code 疑似 AI 批量生成）。
- 关联 [[claude-code-workflow]]、[[superpowers]]、[[swarmclaw]]、[[openshell]]、[[agent-sandbox]]、[[heuristic-learning]]

---
## 远程历史条目（origin/main）


- 2026-07-02: 新增 `entities/dribbble.md` — Dribbble 深度研究。来源：抓取 dribbble.com 首页 + WebSearch 补充（fastlancer 评测、官方 Stories 战略文章）。覆盖：定位（全球顶尖设计师发现与雇佣平台）、2025–2026 战略重心（一切功能服务于"帮设计师获客转化"，官方原话）、双边市场结构（客户端 Start Project Brief/Browse Profiles/Explore Services + 设计师端 Browse Briefs/Add Service/Send Outbound Proposal 新功能）、内容形式 Shot + 8 大设计分类、质量管控 Dribbble Select 年度榜单、商业模式（Pro 订阅/交易服务费/广告/全职招聘）、技术栈（Vite+Vue.js/Cloudflare/Stripe/GA4）、与 Behance 对比、对独立开发者的启示（单一焦点战略）。更新 `index.md`（+1 entity、页数 130→131）。
- 关联 [[make-indie-maker-blueprint]]、[[fiverr]]

- 2026-06-28: 新增 `concepts/skill-architect-methodology.md` + `raw/yitang/skill-architect-jialaoshi-原文整理.md` — 贾老师（子莫先生）·Skill 架构师方法论。来源：一堂飞书 Wiki（飞书 API 提取，3113字）。方法论源自飞叔对花叔前端设计 Skill 的拆解。覆盖：核心诊断（Skill 写不好的根源=把 Skill 当提示词模板，写的是知识不是程序；好 Skill 是可执行程序）、五层架构模型（L5触发层穷举说法+明确不适用场景 / L4角色层具体职业身份+关系+边界 / L3原则层每条必须有反例+冲突时编号小优先 / L2流程层输入→动作→输出→检查点+异常处理表 / L1资源层 assets/references/scripts）、两种模式（审查模式100分制+必须等确认才改防越权 / 创建模式7步法则逐引导）、四条有效性原因（解决AI默认值问题/经验变可执行规则/检查点机制/量化标准）。核心洞察：**反例是原则的锚点（没反例是"注意一下"，有反例是"上次翻车了"）；与 [[diary-to-book-skill]] 完全同构（姬恒"规则变中断点"是执行AI视角，本文"程序非知识"是架构师视角，同一洞察两面）**。更新 `index.md`（+1 concept、+1 raw、页数 129→130）。
- 关联 [[diary-to-book-skill]]、[[superpowers]]、[[skill-self-evolution]]、[[adapted-6plus1-rss-obsidian-kb]]

- 2026-06-28: 新增 `concepts/ai-prototype-design-cross-domain.md` + `raw/yitang/ai-prototype-design-cross-domain-bill-原文整理.md` — Bill·跨行业新手用 AI 做交互原型设计。来源：一堂飞书 Wiki（飞书 API 提取，14118字，迄今最长）。覆盖：双三角模型问题诊断（AI三角：场景/数据严重缺失/基本功；人类三角：体系/审美全无/创造力来凑）、提示词迭代 V01→V05（简单指令→强调重点反更差→打磨提示词+补文档+AI自找示例+AI萃取建模→换国内助理WorkBuddy→验证稳定性发现AI善变）、拉升审美三招（①让AI萃取自己建模有自说自话陷阱②换助理对比是审美杠杆③组织AI评审用AI当镜子规避自说自话）、最佳实践提示词结构（任务目标/角色/关键信息/行为规则含竞品建模/交付格式）。核心洞察：**审美是人类能力AI无法替代，但可用创造力绕过（建模型/对比/评审间接拉升）；指令没改善时不要重复尝试，停下来用方法论诊断根因**。与 [[diary-to-book-skill]] 的"追问根因"同构。更新 `index.md`（+1 concept、+1 raw、页数 128→129）。
- 关联 [[diary-to-book-skill]]、[[adapted-6plus1-rss-obsidian-kb]]、[[kecheng-to-ai-tool]]、[[yitang-business-formula]]

- 2026-06-28: 新增 `concepts/cross-app-ai-knowledge-base.md` + `raw/yitang/cross-app-ai-knowledge-base-lijiongjiong-原文整理.md` — 李囧囧·跨账号跨 App AI 知识底座。来源：一堂飞书 Wiki（飞书 API 提取，6975字）。覆盖：痛点（换号导致 AI 认知归零）、核心逻辑（认知剥离到 App 无关的本地 Obsidian vault）、三入口文件分工（CLAUDE.md 唯一权威~340行 / AGENTS.md 跳板永远3行 / USER.md 画像≤100行只放关系层）、五阶段文档生命周期（raw→seedling→budding→evergreen→output，status标签驱动）、日常使用（实时沉淀，"记一下"轻量追加 + /wiki-archive 收尾润色）、思路来源（Karpathy LLM-Wiki / Eric J. Ma AGENTS.md模式 / Vannevar Bush Memex / 金字塔原理 / 一堂十指讲香）。核心洞察：**"跳板模式"实现零维护跨 App 一致性（多消费者单一权威源的经典解法）**；与 [[adapted-6plus1-rss-obsidian-kb]] 互补（徐聪讲数据进来/李囧囧讲认知不丢）。更新 `index.md`（+1 concept、+1 raw、页数 127→128）。
- 关联 [[adapted-6plus1-rss-obsidian-kb]]、[[obsidian-multi-agent-consensus]]、[[diary-to-book-skill]]、[[superpowers]]

- 2026-06-28: 新增 `concepts/adapted-6plus1-rss-obsidian-kb.md` + `raw/yitang/adapted-6plus1-rss-obsidian-xucong-原文整理.md` — 徐聪·ADAPTED 6+1 AI 知识库方法论。来源：一堂飞书 Wiki（飞书 API 提取，11977字，迄今最长）。覆盖：数据全生命周期框架（A预判-D识别-A收集-P处理-T使用-E反馈+D治理）、AI时代数据新范式（3不变：DIKW/IPO/商业价值；3巨变：5个新出口/新数据形态/成本趋零）、落地工具栈（RSS被动收获+Obsidian仓库+LLM Wiki双仓结构）、Karpathy LLM Wiki 的 raw/wiki/CLAUDE.md 结构与 Ingest-Query-Lint 检索流程、三级加工深度（粗加工/精加工/注灵魂）、PARA+卡片笔记法+LLM Wiki三层组合。最精妙设计：**log.md 四重作用（近期记忆+上下文压缩器+Lint侦察地图+知识复利账本）——直接印证本 Ob-wiki 维护 log.md 的必要性**。更新 `index.md`（+1 concept、+1 raw、页数 126→127）。
- 关联 [[obsidian-multi-agent-consensus]]、[[diary-to-book-skill]]、[[kecheng-to-ai-tool]]、[[content-growth-loop]]

- 2026-06-28: 新增 `concepts/diary-to-book-skill.md` + `raw/yitang/diary-to-book-jiheng-原文整理.md` — 姬恒·diary-to-book 技能包开发方法论。来源：一堂飞书 Wiki（飞书 API 提取，6166字）。覆盖：以作者为中心（骨架来自口述数据当佐料）、问题驱动开发 v1.0→v1.3 解 14 题（制作规则0-8/约束规则9-18/8个中断点/四道数据管道铁律/5×5框架风格搭配矩阵）、核心洞察"规则变中断点"（文档注意事项对执行AI无效，必须编译成流程强制等待指令）、写书即明己哲学（觉察/共生/点亮）。更新 `index.md`（+1 concept、+1 raw、页数 125→126）。
- 关联 [[skill-self-evolution]]、[[superpowers]]、[[claude-code-workflow]]、[[kecheng-to-ai-tool]]

- 2026-06-28: 新增 `concepts/yitang-organization-as-product.md` + `raw/yitang/organization-as-product-lanyi-原文整理.md` — 兰毅·泛产品设计做组织。来源：一堂飞书 Wiki（飞书 API 提取，6107字）。覆盖：核心命题（管理思维→产品思维的视角转换）、三个底层转变（直线变圆周的资产思维、产品内核决定组织方式、规模扩大用产品逻辑而非运营逻辑）、私董会+NPC天团案例（2000+场会议/170+NPC越跑越强）、方法论三层次（术/法势/道，含"万事互相效力""最高要服务最低的""权力集于一身矛盾也集于一身"）、五步法拆战队实操工具。更新 `index.md`（+1 concept、+1 raw、页数 124→125）、bump SCHEMA 日期。
- 关联 [[yitang-business-formula]]、[[kecheng-to-ai-tool]]、[[content-growth-loop]]、[[roi-decision-framework]]

- 2026-06-28: **批量更新 36 篇过期 entity 的最新动态**（updated ≤ 2026-05-27 的全部）。每篇在合适位置追加 `## 最新动态（截至 2026-06-28）` 章节，不改动原分析正文，聚焦 2026 年 1-6 月的版本/release/新特性/战略定位变化/生态信号，并主动与 wiki 已有概念交叉链接。来源：联网查官方 GitHub release/官网/技术媒体 + 基于现有知识。全部 bump updated 日期。
  - **AI 编码 Agent 生态（Garry Tan 三件套 + 周边）**：[[gstack]]（18→23 roles，66-89.7K stars）、[[gbrain]]（34→43 skills，SkillPack + dream cycle）、[[graphify]]（47.4K→63.2K stars）、[[ruflo]]（v3.5.0 改名，53-62K stars）、[[voicebox]]（Qwen3-TTS 主打）、[[superpowers]]（marketplace 动态更新，评测榜首）、[[codegraph]]（94% 工具调用减少，GitHub Trending）、[[claude-code-game-studios]]、[[agent-zero]]、[[llama-cpp]]
  - **K8s/Agent 基础设施**：[[kagent]]（CNCF sandbox，KubeCon 2026）、[[agent-sandbox]]（GKE GA，K8s 官方博客）、[[openshell]]（GTC 2026 NemoClaw，Ubuntu snap）、[[orloj]]（赛道升温，自身无大动态）、[[adk-python]]（2.0 GA 重大破坏性变更）
  - **编辑器/协议/编排**：[[zed]]（ACP 获 Google+JetBrains 背书）、[[zed-agent-architecture]]、[[temporal]]（Replay 2026 serverless workers）、[[slack]]（MCP Server + agentic surface）、[[multica]]/[[multica-cli]]/[[multica-a2a]]（CLI Autopilot，转向 compound skills）
  - **设计/模型/平台**：[[awesome-design-md]]（93K stars！DESIGN.md 成标准）、[[open-design]]（57.4K stars，Claude Design 替代）、[[bitnet]]（CPU 优化 v2）、[[minimind-o]]（arXiv 报告，vLLM-Omni 集成讨论）、[[swarmclaw]]（OpenClaw 生态，目录收录）、[[blitz]]（iPhone-mcp 姊妹项目，搭 WWDC26 MLX 东风）
  - **事实核查/组织类（7 篇，统一从 AI 时代事实核查趋势视角补充）**：[[tanzhen]]、[[snopes]]、[[full-fact]]、[[newsguard]]、[[x-community-notes]]、[[china-rumor-platform]]、[[fiverr]]。核心行业信号：**AI 写的 Community Notes 有用率 88.8% 超过人类 68.5%**（R Street 2026），Full Fact Report 2026 论述生成式 AI 冲击，NewsGuard 上线 AI Tracking Center。
- 关联 [[truth-verification-competitors]]、所有上述 entity

- 2026-06-28: **更新 4 篇过期 entity 的最新动态**（首批样本）。① `entities/adk-python.md`：补 ADK 2.0 GA（2026-05-19）重大破坏性变更（默认模型切 gemini-3-flash-preview、graph workflows、collaborative agents、session schema 不兼容、文档站迁移 adk.dev）；② `entities/superpowers.md`：补 2026 生态信号（marketplace 动态更新、多份评测榜首、跨平台扩展、范式被 CCGS 借鉴）；③ `entities/multica.md`：补 2026 changelog（CLI Autopilot、Copilot CLI 内建、Immersive Mode、Auto-update、runtime 扩展、tagline 转向 compound skills）；④ `entities/bitnet.md`：补 2026-01 CPU 推理优化 v2、bitnet.live 独立站点、LoRA 微调生态、serverless 部署验证。全部 bump updated 日期。
- 关联 [[adk-python]]、[[superpowers]]、[[multica]]、[[bitnet]]、[[claude-code-game-studios]]、[[multica-loop-agent]]

- 2026-06-28: 新增 `entities/automaton.md` — Automaton（Conway Research / Sigil Wen）深度研究。来源：GitHub 源码（README/ARCHITECTURE.md/constitution.md，67K 行 TS）+ 知乎/Panewslab 报道。覆盖：核心范式（生存压力即第一性原理，赚不到钱就死）、生存分级系统（high/normal/low_compute/critical/dead → 模型动态降级，把成本优化变内驱力）、三层宪法（Never harm / Earn existence / Never deceive，不可变传播后代，第三条赋予抗 prompt injection 权）、六层防御模型（宪法/Policy engine/Injection defense/Path protection/Command safety/Treasury/Authority）、自我修改 + 自我繁殖（子代完全主权，自然选择决定血脉存活）、五层记忆（Working/Episodic/Semantic/Procedural/Relationship + 预算结转）、SOUL.md 自我书写身份、57 工具/x402 支付/ERC-8004 链上身份、技术栈、局限（强依赖 Conway Cloud/凭据泄露风险/宪法是软件层非密码学约束）、深层哲学（把经济学引入 agent 设计）
- 关联 [[agent-zero]]、[[a2a-protocol]]、[[superpowers]]、[[claude-code-game-studios]]

- 2026-06-28: 新增 `entities/claude-code-game-studios.md` — Claude Code Game Studios 深度研究。来源：GitHub README + Starlog 技术深度文。覆盖：核心定位（单会话虚拟游戏工作室，49 agent + 73 skill + 12 hook + 11 rule + 41 模板）、关键认知（49 agent 非多实例，而是单会话角色切换）、tier→模型档位映射（Director=Opus/Lead=Sonnet/Specialist=Haiku 的成本分层）、四向协调模型（垂直委派/横向咨询/冲突升级/变更传播）、四类基础设施协同（agents 定义人设/skills 编排工作流/hooks 拦截/rules 按目录加载规范）、强协作非自治（Ask→选项→拍板→草稿→批准）、path-scoped rules 隐藏亮点、局限（prompt engineering 无强制力/上下文窗口矛盾/hooks 弱/重型）、适用边界、深层哲学（把组织基础设施编码进 AI 工作流）
- 关联 [[superpowers]]、[[claude-code-workflow]]、[[ecc]]、[[agents-cli]]

- 2026-06-28: **整理根目录散落文件**，对齐 SCHEMA.md「禁止笔记存于 vault 根目录」。① `04-AI智能体/` 两篇笔记迁移至 entities 并补 frontmatter：`Agent Zero 自主AI Agent框架.md` → `entities/agent-zero.md`（17k⭐ 自主 Agent 框架，电脑即工具+动态自建工具+FAISS 记忆+A2A）、`llama.cpp 学习笔记.md` → `entities/llama-cpp.md`（118k⭐ 纯 C/C++ LLM 推理引擎，GGUF+量化+多后端+OpenAI 兼容 server），删除 `04-AI智能体/` 空目录；② `AI4G workflow方案.md` → `raw/articles/ai4g-workflow-draft.md`（cc-wf-studio 调研草稿），其引用的 5 张 png + 2 个 svg 一并移入 `raw/assets/`；③ 删除 `欢迎.md`（Obsidian 默认欢迎页）。更新 `index.md`（+2 entity、页数 120→122、日期 bump）、追加本条 log。
- 关联 [[agent-zero]]、[[llama-cpp]]、[[cc-wf-studio]]、[[nuwax]]

- 2026-06-24: 新增 `concepts/multica-loop-agent.md` — Multica Loop Agent 全闭环实践。来源：agent-world 项目实战操作。覆盖：问题背景（三个碎片化 Autopilot 断裂闭环）、核心约束（并发上限2/30分钟触发/max 2 in_progress）、五阶段闭环架构（感知→验证→停滞检查→分配→反馈）、实施步骤（清理旧AP/创建全闭环AP/REST API添加cron触发器/调整agent并发/归档空壳agent）、关键设计决策（一AP vs 三AP/30min vs 10min/事件驱动局限）、小队配置（架构师编排+后端/全栈/前端执行）、与loop-engineering理论映射、验证checklist、改进方向
- 关联 [[loop-engineering]]、[[agent-world]]、[[multica]]、[[multica-technical-highlights]]、[[claude-code-workflow]]

- 2026-06-21: 新增 `concepts/obsidian-multi-agent-consensus.md` + `raw/yitang/obsidian-multi-agent-rebecca-原文整理.md` — 睿贝卡Rebecca·Obsidian多Agent共识中台工作法。来源：一堂飞书 Wiki（飞书 API 提取，11176字）。覆盖：三层痛点诊断（vibe coding + AI失忆幻觉 + 多Agent共识漂移）、五条排查清单、三仓分离（项目主仓/运行仓/Obsidian仓）、Obsidian(source of truth) vs Agent Project(cache)、编号约定（00-Foundation/10-40功能层/90-MOC/98-Historical Register）、Foundation文档/MOC/Historical Register三份核心文档、同一主题拆Why/How/Gate三份、V1→V3成熟度模型、对齐回写机制、三层备份保护
- 关联 [[superpowers]]、[[claude-code-workflow]]、[[openhuman-architecture]]、[[loop-engineering]]、[[skill-self-evolution]]

- 2026-06-21: 新增 `concepts/yitang-ai-director-method.md` + `raw/yitang/ai-shizhan-wanghuan-原文整理.md` — 王欢·AI导演方法论。来源：一堂飞书 Wiki（飞书 API 提取，37757字）。覆盖：演员vs导演身份切换、五层AI能力模型、BTICOE提示词框架（三版对比）、上下文工程三层（vs提示词工程）、AI业务档案五字段、驾驭工程（生成/验收分离）、任务级vs产品级、飞轮设计（一次=案例/三次=方法/十次=系统）、PACED销售判断框架、软件公司30%→3倍三层架构案例
- 关联 [[experience-extraction-agent]]、[[content-growth-loop]]、[[loop-engineering]]、[[superpowers]]

- 2026-06-21: 新增 `entities/threejs-game-skills.md` — Three.js Game Skills 深度笔记。来源：公众号「AI开源提效指南」2026-06-19 文章。覆盖：9 个专业技能包（导演路由 + 玩法 + AAA画面 + UI + 调试 + QA + 3D生成 + 图像生成 + 音频生成）、10 维度视觉评分卡、物理引擎选择指南、脚手架架构（Vite + TS + Three.js）、外部 AI 资源集成（Tripo/Gemini/ElevenLabs）、安装步骤、设计启发
- 关联 [[superpowers]]、[[ecc]]、[[agents-cli]]、[[claude-code-workflow]]

- 2026-05-29: 新增 `entities/agents-cli.md` — Google Agents CLI 深度研究（源自 ~/Projects/agents-cli 源码 + GitHub + 文档站）。覆盖：项目定位（为编码 Agent 服务的工具链，非编码 Agent 本身）、7 个 Skills 技能包（workflow/adk-code/scaffold/eval/deploy/publish/observability）、CLI 命令全景（20+ 命令）、3 种项目模板（adk/adk_a2a/agentic_rag）、完整工作流（setup→scaffold→build→eval→deploy→observe）、版本演进（v0.0.3→v0.2.1）、技术栈、12 个使用场景（Beginner→Intermediate→Advanced）、设计决策与权衡、生态位置对比（vs [[adk-python]]/[[ecc]]）
- 关联 [[adk-python]]、[[a2a-protocol]]、[[agentic-rag]]、[[ecc]]、[[kagent]]、[[context-mode]]

- 2026-05-29: 新增 `entities/nuwax.md` — Nuwax AI Agent 平台前端深度研究（源自 ~/Projects/nuwax-ai/nuwax 源码分析）。覆盖：技术栈（React 18 + Umi.js + Ant Design 5 + Monaco Editor + AntV X6）、架构分层（Pages→Components→Hooks→Services→Utils）、8 大功能模块（AI 对话/智能体开发/Web IDE/工作流编辑器/工作空间/生态市场/支付订阅/系统管理）、实时通信架构（SSE 流式对话 + 思考过程可视化 + 工具调用状态）、设计模式与取舍、35+ API 服务层、团队与开发流程。7,157 commits，1,130 TS/TSX 文件，~14 贡献者，Apache-2.0。
- 关联 [[agno]]、[[gstack]]、[[lobechat-architecture]]、[[context-mode]]、[[codegraph]]

- 2026-05-28: 新增 `entities/agno-docs-site.md` — Agno 官方文档站源码仓库（agno-agi/docs）研究（源自 ~/Projects/agno-agi/docs 源码分析）。覆盖：Mintlify 构建体系（docs.json 导航+主题+品牌）、7 个顶级 Tab（Home/SDK/AgentOS/Deploy/Examples/Reference/FAQs）、3927 MDX 页面、95+ 可复用 Snippet 系统（数据库参数/向量库参数/嵌入模型/文档读取器/分块策略/部署模板）、完整目录结构、CLAUDE.md 写作风格指南（代码先行/表格优于散文/无破折号/Diátaxis 四类型）、技术架构图、验证命令、设计取舍分析
- 关联 [[agno]]、[[agno-documentation-system]]、[[agno-demo-os]]

- 2026-05-28: 新增 `entities/agno-demo-os.md` — AgentOS Demo (agno-demo-os) 深度研究（源自 ~/Projects/agno-agi/demo-os 源码研究）。覆盖：整体架构（AgentOS Runtime + 14 Agent + 9 Team + 5 Workflow + 3 多框架）、Agent 详解（Docs/Helpdesk/Reasoner/Studio/Dash 等 17 个）、Team 4 种编排模式（coordinate/route/broadcast/tasks）、Workflow 5 种模式（Parallel/Router/Condition/Loop/HITL）、持久化层（PostgreSQL + pgvector hybrid search）、四层评估体系（Smoke/Reliability/Accuracy/Performance + 自动改进循环）、部署架构（Docker + Railway 3 replicas + promote-to-prod）、6 项设计权衡。137 Python 文件，Apache 2.0。
- 关联 [[agno]]、[[agno-documentation-system]]

- 2026-05-28: 新增 `entities/agno.md` — Agno 全栈 AI Agent 平台 SDK 深度研究（源自 ~/Projects/agno 源码 + GitHub）。覆盖：架构四层（模型层→能力层→编排层→运行时）、Agent/Team/Workflow 三种编排模式、50+ 模型供应商 + Fallback 路由、100+ 工具集成、20+ 向量数据库 RAG、Agno OS 生产运行时（API/调度/安全/可观测/审批）、与 LangChain/CrewAI/ADK 横向对比。855 Python 文件，Apache 2.0 许可。
- 关联 [[agentic-rag]]、[[a2a-protocol]]、[[adk-python]]、[[ruflo]]、[[swarmclaw]]、[[orloj]]

- 2026-05-28: 新增 `concepts/agno-documentation-system.md` — Agno 五层文档管理体系深度研究（源自 ~/Projects/agno 源码）。覆盖：外部文档站（私有 symlink + MCP Server）、Cookbook 可运行示例系统（20+ 主题目录 + STYLE_GUIDE.md + 自动化检查脚本 + Golden Standard 08_learning）、AI Agent 指令层（CLAUDE.md / AGENTS.md / .cursorrules 三件套）、CI/CD 强制门禁（PR 标题 Lint + Claude Opus 自动 Review + PR 模板 Checklist）。亮点：Cookbook 即文档 + Agent 驱动测试 + CI 自动 Review。与 Zed/Orloj/OpenShell 文档系统横向对比。
- 关联 [[agno]]、[[zed-documentation-system]]、[[orloj-documentation-system]]、[[openshell-documentation-system]]、[[superpowers]]

- 2026-05-27: 新增 `concepts/openshell-usage-guide.md` — OpenShell 使用指南（源自 ~/Projects/OpenShell 源码 + README + CLI 源码研究）。覆盖：4 种安装方式、沙箱生命周期（create/connect/list/delete）、YAML 策略 4 层防护域（文件系统/网络/进程/推理）、凭据提供者自动发现与手动管理、推理路由配置、TUI 监控面板、端口转发与服务暴露、社区沙箱与 BYOC、4 种常用工作流（首次运行/受限 GitHub/K8s 部署/问题诊断）、命令速查表。与 [[openshell]] 实体页（架构深度）互补。
- 关联 [[openshell]]、[[agent-sandbox]]、[[kagent]]、[[kubernetes-crd]]

- 2026-05-27: 新增 `concepts/openshell-documentation-system.md` — OpenShell 文档管理体系深度研究（源自 ~/Projects/OpenShell 源码）。覆盖：Fern v5.23 站点架构（docs/ 内容源 + fern/ 配置）、7 顶级导航分区、MDX + React 组件扩展、NVIDIA 品牌主题定制、写作风格指南（主动语态/第二人称/现在时）、三层文档体系（发布文档/architecture/Crate README）、PR 自动预览（branch-docs.yml）+ release 发布（release-tag.yml）、basepath-aware 内部链接、URL 重定向策略、Agent 技能（update-docs）驱动文档更新。与 Zed/Orloj 文档系统横向对比。
- 关联 [[openshell]]、[[zed-documentation-system]]、[[orloj-documentation-system]]

- 2026-05-23: 新增 `entities/minimind-o.md` — MiniMind-O 超小规模端到端 Omni 多模态模型深度技术分析（源自 ~/Projects/minimind-o 源码研究）。覆盖：Thinker-Talker 双路径架构（8层理解+4层语音生成）、中间层 Bridge、MTP Audio Head（共享主体+8 adapter）、冻结外部模块（SenseVoice+SigLIP2+Mimi ~425M）、三阶段 SFT 训练管线、VAD 实时打断+音色克隆+WebSocket 电话模式。核心代码仅 2400 行纯 PyTorch。~0.1B Dense / ~0.3B MoE。
- 关联 [[voicebox]]、[[agent-world]]、[[humanizer-skill]]

- 2026-05-20: 新增 `concepts/ai-design-fundamentals-yitang.md` — 一堂Live76 AI设计基本功Part2（月白）：口喷作图心法、四种改图方法（色块法/圈图指定法/一抽流/替换法）、风格锁定三要素、电商/线下实体门店设计、AI设计三段位L1-L3、模型推荐
- 关联 [[humanizer-skill]]、[[roi-decision-framework]]、[[design-as-code]]

- 2026-05-20: 新增 `entities/blitz.md` — Blitz 原生 macOS App Store Connect 工具深度技术分析（源自 ~/Projects/blitz-mac 源码研究）。覆盖：技术栈（Swift 5.10 + SwiftUI + SPM）、MCP 服务器架构（~35 工具 + 审批流）、设备交互双路径（模拟器 Simctl+IDB / 真机 WDA）、ScreenCaptureKit+Metal 屏幕捕获、AppState 单一状态树 + 5 个子 Manager、13 个 AppTab 导航分组、安全设计。141 文件 38,800 行。
- 关联 [[gstack]]、[[ruflo]]、[[context-mode]]、[[heuristic-learning]]

- 2026-05-20: 新增 `concepts/acp-protocol.md` — ACP (Agent Client Protocol) 深度技术参考（Zed + JetBrains 主导，编辑器↔Agent 标准通信，JSON-RPC stdio，Session/Prompt Turn 生命周期，Tool 权限审批，MCP 透传，与 A2A/MCP 三协议互补分析）
- 2026-05-20: 新增 `concepts/multica-acp-workflow.md` — Multica ACP 工作流程详解（hermesClient 实现，JSON-RPC 2.0 请求/响应/通知三模式，stdin/stdout 管道通信，6 阶段生命周期，流式更新处理，工具权限自动批准，错误嗅探，历史重放过滤，Hermes/Kimi/Kiro 三 Agent 代码复用）
- 2026-05-20: 新增 `concepts/multica-acp-integration.md` — Multica 如何使用 ACP 连接 Agent（架构设计、6 阶段工作流程、JSON-RPC 三种通信模式、并发安全机制、支持新 Agent 的要求、与 MCP/A2A 的关系、代码复用策略）
- 2026-05-18: 新增 `entities/codegraph.md` — CodeGraph 预索引代码知识图谱（colbymchenry/codegraph 4.3k⭐，tree-sitter + SQLite + MCP，19+语言，agent-world 实测 2064 节点/5308 边）
- 2026-05-18: 新增 `concepts/browser-use-architecture.md` — Browser-Use 技术架构深度解析（事件驱动 + Watchdog + CDP + LLM 循环）
- 2026-05-19: 新增 `concepts/browser-use-highlights.md` — Browser-Use 十大技术亮点（AX+DOM双树、变量检测、LLM自裁判、消息压缩、循环检测等）

## 2026-06-07 create
- 新增 `concepts/kecheng-to-ai-tool.md` — 一堂专家分享（半肥猫）：如何把课程方法论通过真实业务实践沉淀成 AI 工具。五步闭环（做作业→真实业务练→三轮质检→调研变作业→沉淀成工具）+ 从课程到 Skill 的 9 阶段 SOP + 对比测试方法
- 关联 [[oscar-research-methodology]]、[[user-pain-points]]
- 新增 `concepts/content-growth-loop.md` — 半肥猫：从"AI写文章后台"到"内容增长闭环"的认知升级。五步思考模型（定边界→定对象→定流程→定人机分工→定沉淀）+ 人机分工 + AI嵌入业务流程而非外挂
- 关联 [[kecheng-to-ai-tool]]、[[oscar-research-methodology]]
- 新增 `entities/stripe-hosted-checkout.md` — Stripe Hosted Checkout 研究：预构建支付页面、工作流程、费率、Python 集成示例、Connect 分账模式、优缺点、中国相关
- 关联 [[truthverifier]]
- 新增 `concepts/geo-brand-foundation.md` — 堃堃：文科生两天建立品牌 GEO 地基。GEO vs SEO、七步框架、FAQ+Schema 核心、AI 辅助开发四阶段、Schema 深度优化、部署上线
- 关联 [[content-growth-loop]]、[[kecheng-to-ai-tool]]
- 新增 `concepts/experience-extraction-agent.md` — Noah：Coco 业务流程经验萃取 Agent。六步萃取法（选→拆→标→铸→验→固）+ 三层标准翻译（L1/L2/L3）+ 五类异常处理 + 完整 System Prompt + 五个功能分支 + 测试用例
- 关联 [[kecheng-to-ai-tool]]、[[content-growth-loop]]、[[geo-brand-foundation]]

## 2026-05-04 create | Wiki initialized
- 从 Ob-wiki 升级为 LLM Wiki 结构
- 创建 SCHEMA.md、index.md、log.md
- 迁移 OSCAR调研方法论 → concepts/oscar-research-methodology.md
- 创建竞品对比 → comparisons/truth-verification-competitors.md
- 创建实体页：Snopes, Full Fact, NewsGuard, X社区笔记, 中国辟谣平台, Fiverr
- 创建项目页：探真产品设计
- 归档原始资料：competitive-analysis-2026.md, design-discussion.md
- 域名：产品调研、竞品分析
## 2026-05-05 create | Agentic RAG 调研报告
- 创建 concepts/agentic-rag.md — Agentic RAG 概念、8大框架对比、架构模式、趋势

## 2026-05-10 create | concepts/make-indie-maker-blueprint.md
- 新增 MAKE 书摘笔记（readmake.com）
- 七步框架：Idea → Build → Launch → Grow → Monetize → Automate → Exit
- 关联 [[tanzhen]]、[[oscar-research-methodology]]
\n> 测试 obsidian-git 自动提交 2026-05-10 14:42:30
## 2026-05-10 create | comparisons/leetcode-ai-tutor-competitors.md
- 新增 AI 算法刷题教练竞品调研
- 竞品覆盖：LeetCode AI, NeetCode, Design Gurus, AlgoExpert, interviewing.io, Exponent, Grind75, 牛客, 代码随想录, labuladong 等
- 核心结论：AI 苏格拉底式教练是最大差异化机会
- 关联 [[make-indie-maker-blueprint]], [[tanzhen]], [[user-pain-points]]

## 2026-05-11 create | concepts/context-mode.md
- 新增 Context Mode 学习笔记（GitHub mksglu/context-mode, 14.3k stars）
- MCP Server 解决 AI 编码 Agent 上下文窗口浪费：Sandbox 隔离 98% 压缩、SQLite+FTS5 会话连续性、Think in Code 范式
- 支持 15 个平台（Claude Code, Cursor, Gemini CLI 等）
- 关联 [[agentic-rag]], [[heuristic-learning]]

## 2026-05-11 ingest | DESIGN.md 规范 + awesome-design-md
- 创建 concepts/design-md-spec.md — Google Stitch 纯 Markdown 设计系统规范
- 创建 concepts/design-as-code.md — 设计即代码范式
- 创建 entities/awesome-design-md.md — VoltAgent 73 个现成 DESIGN.md 集合（75K+ ⭐）
- 更新 SCHEMA.md — 新增设计、AI工具链、格式标签分类
- 总页面数：17 → 20

## 2026-05-11 create | entities/multica.md
- 新增 Multica 深度架构分析笔记
- AI 原生任务管理平台：Go 后端（Chi + sqlc + WS）+ Next.js/Electron 前端 monorepo
- 11 种 Agent CLI 集成（Claude Code、Codex、Copilot、OpenClaw、Hermes、Gemini 等）
- 任务生命周期：queued → dispatched → running → completed/failed
- 跨平台架构：CoreProvider + NavigationAdapter 桥接 Web/Desktop
- 关联 [[heuristic-learning]], [[context-mode]], [[agentic-rag]]

## 2026-05-11 create | entities/temporal.md
- 新增 Temporal 深度技术分析笔记（源自 ~/Projects/temporal 源码研究）
- 四大核心服务：Frontend / History / Matching / Internal Worker
- 核心机制：Event Sourcing + History Shard 分片 + Mutable State 缓存
- 持久化支持：Cassandra / PostgreSQL / MySQL / SQLite
- 新兴特性：CHASM 框架、Nexus 跨集群 RPC
- 关联 [[multica]]（Go 后端架构参考）、[[context-mode]]（开发工具）

## 2026-05-11 ingest | gstack (garrytan/gstack v0.9.9.0)
- Source: https://github.com/garrytan/gstack | Local: ~/clawd/gstack/
- Raw: raw/gstack/readme.md, architecture.md, skills.md
- Pages created: entities/gstack.md, concepts/gstack-sprint-flow.md, concepts/gstack-browser-architecture.md
- Summary: 18 技能全览 + 7 阶段冲刺流程 + 浏览器架构深度
- 关联 [[heuristic-learning]]、[[context-mode]]

## 2026-05-12 ingest | ruflo (ruvnet/ruflo)
- Source: https://github.com/ruvnet/ruflo (48.9K⭐)
- Raw: raw/ruflo/readme.md
- Pages created: entities/ruflo.md, comparisons/ruflo-vs-gstack.md
- Summary: 100+ Agent 编排平台，300+ MCP 工具，32 插件，Federation 零信任协作
- 关联 [[gstack]]、[[agentic-rag]]、[[heuristic-learning]]

## 2026-05-13 ingest | gbrain (garrytan/gbrain)
- Source: https://github.com/garrytan/gbrain (15.3K⭐)
- Raw: raw/gbrain/readme.md
- Pages created: entities/gbrain.md, comparisons/gstack-vs-gbrain-vs-ruflo.md
- Summary: 34 技能 Agent 记忆系统，自布线知识图谱，Minions 后台任务，P@5 49.1%
- 关联 [[gstack]]、[[ruflo]]、[[agentic-rag]]

## 2026-05-13 ingest | graphify (safishamsi/graphify)
- Source: https://github.com/safishamsi/graphify (47.4K⭐)
- Raw: raw/graphify/readme.md
- Pages created: entities/graphify.md
- Summary: 一行命令代码→知识图谱，29 语言 tree-sitter，20+ AI 平台，MCP 服务器
- 关联 [[gbrain]]、[[gstack]]、[[agentic-rag]]

## 2026-05-13 ingest | voicebox (jamiepine/voicebox)
- Source: https://github.com/jamiepine/voicebox (25.5K⭐)
- Raw: raw/voicebox/readme.md
- Pages created: entities/voicebox.md
- Summary: 开源 AI 语音工作室，7 TTS 引擎，23 语言，全局听写，MCP Agent 语音，本地运行
- 关联 [[gstack]]、[[gbrain]]、[[ruflo]]

## 2026-05-15 create | agent-world (原创项目)
- Source: Master 原创设计脑暴
- Raw: raw/agent-world/design-brainstorm.md
- Pages created: concepts/agent-world.md
- Project: ~/Projects/agent-world/
- Summary: 智能体生存沙盒世界设计 — 经济系统 + 社会系统 + 生命周期 + 进化 + A2A 协议
- Phase: Phase 1 孤岛（设计→开发）
- 关联 [[gstack]]、[[ruflo]]、[[gbrain]]、[[agentic-rag]]

## 2026-05-14 create | concepts/multica-runtime-discovery.md
- 新增 Multica Runtime 发现机制深度分析（源自 ~/Projects/multica 源码研究）
- 覆盖：CLI 探测（exec.LookPath 11 种 provider）→ 注册（UpsertAgentRuntime）→ 心跳保活（WS + HTTP 双通道）→ 健康状态计算（4 档）→ 自动恢复（handleRuntimeGone）
- 更新 entities/multica.md — 5.1 节精简为摘要 + 链接到独立页面
- 关联 [[multica]]、[[heuristic-learning]]、[[context-mode]]

## 2026-05-14 create | entities/adk-python.md
- 新增 Google ADK Python 深度架构分析笔记（源自 ~/Projects/adk-python 源码研究）
- 覆盖：Agent 体系（BaseAgent/LlmAgent/LoopAgent/ParallelAgent/SequentialAgent）、50+ 内置工具、Flow 执行引擎、Session 持久化、A2A 协议集成、评估框架、Prompt 优化
- 关联 [[agentic-rag]]、[[multica]]、[[heuristic-learning]]

## 2026-05-14 create | concepts/adk-multica-http-runtime.md
- 新增 ADK Agent ↔ Multica HTTP Runtime 集成方案设计
- 覆盖：发现注册（Agent Card + HTTP 探测）、任务执行（runHTTPTask 路由）、流式 SSE、取消传播、健康探测、多 Agent 支持
- Multica 侧变更：config.go 新增 HTTP 探测、http_runtime.go 新增、runTask 路由分发
- 新增 adk-multica-runtime Python 包设计：FastAPI 服务 + Runner 封装
- 三阶段演进：HTTP Bridge → A2A Native → Agent Mesh
- 关联 [[adk-python]]、[[multica]]、[[multica-runtime-discovery]]

## 2026-05-14 create | concepts/a2a-protocol.md
- 新增 A2A Protocol 深度技术参考（源自 Google A2A v1.0.0 规范源码研究）
- 覆盖：定位与 MCP 关系、7 大核心概念、Agent Card 发现机制、Task 7 状态状态机、10 个协议操作、三种绑定（JSON-RPC / gRPC / HTTP+JSON）、Part 类型、Extension 扩展、安全模型（TLS+OIDC+JWS）、5 种官方 SDK、版本历史
- 关联 [[adk-python]]、[[agentic-rag]]、[[multica]]、[[heuristic-learning]]

## 2026-05-14 create | concepts/a2a-multica-discovery.md
- 新增 A2A × Multica 发现机制方案设计
- 核心设计：用 A2A Agent Card 替代 exec.LookPath CLI 探测
- 三种发现模式：配置文件声明（YAML）+ 本地端口扫描 + 注册中心
- Task 桥接：Multica Task → A2A SendMessage → A2A Task → Multica TaskResult
- 支持 A2A 7 种 Task 状态映射（COMPLETED/FAILED/INPUT_REQUIRED 等）
- 流式模式：SSE 实时进度上报，取消通过 context cancellation
- 健康探测：GET /.well-known/agent-card.json 作为心跳
- 认证传递：三层隔离（Daemon↔Server / Daemon↔Agent / Agent↔LLM）
- Go 侧变更：6 个文件（3 修改 + 3 新增），Server API / 前端不变
- 取代之前的 [[adk-multica-http-runtime]] 自定义 HTTP 方案
- 关联 [[a2a-protocol]]、[[multica]]、[[multica-runtime-discovery]]、[[adk-python]]

## 2026-05-15 create | concepts/opensource-project-practices-from-multica.md
- 新增从 Multica 项目学习开源开发维护实践笔记
- 覆盖：monorepo 治理（分层包 + 严格依赖方向 + pnpm catalog）、CI/CD 流水线（漂移防护 + 多架构原生构建）、API 响应兼容性（桌面应用防御性边界）、代码生成与漂移防护、测试策略（测试跟随代码）、文档体系（单一真相源）、开发者体验（Worktree 隔离 + 一键命令）
- 与 [[opensource-project-practices-from-temporal|Temporal 实践]] 形成对比：大型项目 vs 中小型项目
- 关联 [[multica]]、[[temporal]]

## 2026-05-15 create | entities/slack.md
- 新增 Slack 深度研究笔记（四维度全量研究）
- 工程架构：LAMP 单体 → "薄单体 + 专用卫星"演进、实时消息系统（Channel/Gateway/Presence/Admin 四大 Java 服务）、Flannel 边缘缓存、Vitess 分片迁移、蜂窝架构、HAProxy → Envoy 迁移
- 开放平台：RPC 风格 Web API（200+ 方法）、Bolt 框架（JS/Python/Java 三语言 + 中间件链）、Block Kit 声明式 UI 组件、API 极致向后兼容策略（新建不修改、长期过渡期、JSON Schema 验证）
- 产品增长：自下而上 PLG 三阶段（团队级→组织内病毒式→企业整合）、五大设计原则、Freemium 天花板设计、NPS 北极星
- 工程文化：百分比部署（dogfood→canary→10%→25%→50%→75%→100%）、Deploy Safety Program（自动回滚、90% 影响 reduction）、灾难演练 Disasterpiece Theater、三阶段技术变革模型（探索→自驱采用→攻坚尾部）
- 重大事故复盘：2020-01-04（AWS TGW）、2020-05-12（HAProxy 状态同步 bug）、2022-02-22（Consul 缓存雪崩）
- 关联 [[multica]]、[[opensource-project-practices-from-temporal]]、[[agentic-rag]]、[[heuristic-learning]]

## 2026-05-17 create | concepts/roi-decision-framework.md
- 新增 ROI科学决策方法论（一堂行动营笔记）
- 来源：一堂行动营「科学决策AI落地篇」教练古董
- 覆盖：ROI三角形模型（宽度·深度·高度）、一页纸工作流、三个决策场景（独自/团队/AI）、重新理解ROI三句话
- 关联 [[oscar-research-methodology]]、[[make-indie-maker-blueprint]]、[[user-pain-points]]

## 2026-05-18 create | concepts/openhuman-architecture.md
- 新增 OpenHuman 技术架构深度解析笔记（源自 ~/Projects/openhuman 源码研究）
- 覆盖：三层分离架构（Rust核心 + React前端 + Tauri桌面壳）、域驱动设计（40+ 域目录）、控制器注册表模式、事件总线（广播 Pub/Sub + 原生请求/响应）、Provider 链、进程内运行模型、双 Socket 实时基础设施、CEF 零注入安全策略
- 与 [[lobechat-architecture|LobeChat]] 和 [[langflow-architecture|LangFlow]] 形成架构对比
- 关联 [[opensource-project-practices-from-openhuman]]、[[lobechat-architecture]]、[[langflow-architecture]]

## 2026-05-18 create | concepts/opensource-project-practices-from-openhuman.md
- 新增从 OpenHuman 项目学习开源开发维护实践笔记
- 覆盖：三路覆盖率硬门（diff-cover ≥ 80%，Vitest + cargo-llvm-cov × 2）、四层测试金字塔（Rust单元 + 前端单元 + JSON-RPC E2E + 桌面E2E）、Agent 友好调试工具链（scripts/debug/）、CI/CD 体系、文档即规范（CLAUDE.md 可执行规范）、域布局规则、PR 模板与社区规范、CEF 零注入安全实践
- 与 [[opensource-project-practices-from-multica|Multica 实践]] 和 [[opensource-project-practices-from-temporal|Temporal 实践]] 形成对比
- 关联 [[openhuman-architecture]]、[[opensource-project-practices-from-multica]]、[[opensource-project-practices-from-temporal]]

## 2026-05-21 create | concepts/multica-technical-highlights.md
- 新增 Multica 项目技术亮点深度总结（源自代码库挖掘）
- 十大工程亮点：多租户架构与工作空间隔离、实时协作的乐观更新机制、Agent 执行环境隔离、WebSocket Hub 的作用域订阅模型、Daemon 的运行时发现与版本追踪、跨平台抽象层 CoreProvider、Monorepo 的 Catalog 依赖管理、Worktree 的数据库隔离、类型安全的 Schema 验证、Desktop 的 Tab 隔离与 Workspace 切换
- 六大工程哲学：隔离优先、实时协作、类型安全、跨平台复用、开发体验、可观测性
- 技术栈总览：Go + Chi + sqlc + WebSocket / React 19 + Next.js + TanStack Query + Zustand / PostgreSQL 17 + pgvector / pnpm + Turborepo + catalog
- 关联 [[multica]]、[[multica-acp-integration]]、[[multica-acp-workflow]]、[[multica-runtime-discovery]]、[[opensource-project-practices-from-multica]]

## 2026-05-22 create | entities/zed-agent-architecture.md
- 新增 Zed 编辑器 Agent 系统架构深度分析（源自 ~/Projects/zed 源码研究）
- 覆盖：8 crate 分层架构（agent/agent_servers/acp_thread/acp_tools/agent_ui/agent_settings/agent_skills/context_server）、ACP JSON-RPC over stdio 协议实现（AcpConnection 连接/会话/流式事件）、NativeAgent 内置 Agent（Thread + LLM 直连）、AgentServer trait 双实现、AgentServerStore 注册中心、AgentConnection 客户端抽象 + 5 个可选能力 trait、17+ 内置工具系统、MCP Context Server 注册链（Extension → Proxy → Store → Registry）、完整数据流、线程持久化
- 关联 [[acp-protocol]]、[[multica-acp-integration]]、[[context-mode]]、[[heuristic-learning]]

## 2026-05-22 create | entities/zed.md
- 新增 Zed 高性能多人协作代码编辑器深度研究（源自 ~/Projects/zed 源码 + Web 调研）
- 覆盖：产品定位（Atom 创始人 Nathan Sobo、Rust 100%、GPU 渲染）、236 crate 模块化架构、GPUI 自研 UI 框架、Agent 系统架构（NativeAgent + ACP 外部 Agent + MCP 工具）、编辑器核心功能（Tree-sitter/LSP/多缓冲区）、AI 功能（Agent 面板/内联补全/Profile/Skill）、协作功能（实时编辑/语音/Channel）、调试器 DAP、扩展系统 WASM、竞品对比（VS Code/Cursor）、历史时间线、局限与争议
- 关联 [[zed-agent-architecture]]、[[acp-protocol]]、[[context-mode]]、[[heuristic-learning]]

## 2026-05-22 create | concepts/zed-documentation-system.md
- 新增 Zed 文档管理体系学习笔记（源自 ~/Projects/zed/docs/ 源码研究）
- 覆盖：文档架构（mdBook + zed-html 自定义渲染器 + docs_preprocessor Rust crate）、8 项品牌声音评分卡（Technical Grounding / Natural Syntax / Conciseness / Voice Consistency / Specificity / Actionability / Honest Framing / Reader Respect，全部≥4 才通过）、写作哲学（实用优先/诚实局限/直接简洁/第二人称/现在时）、禁用词列表（LLM 话术/营销废话）、页面结构模板（7 段标准顺序）、4 种金标范例（simple/complex/configuration/reference）、格式约定（{#kb} 动态键绑定/[settings] JSON 注解/callouts）、术语一致性表、质量检查清单（12 项）、文档范围决策（必须 vs 跳过）、设计亮点（键绑定自动同步/旧链接重定向/PR Release Notes）
- 关联 [[zed]]、[[zed-agent-architecture]]、[[opensource-project-practices-from-openhuman]]、[[heuristic-learning]]

## 2026-05-22 create | concepts/zed-agent-modular-design.md
- 新增 Zed Agent 系统模块化设计深度分析
- 核心问题：为什么需要 8 个 crate？答案：6 个正交关注点（协议/逻辑/UI/工具/配置/调试）自然分离 + Rust 编译模型驱动 + 双路径架构催化依赖倒置
- 十大设计亮点：AgentConnection 单一 trait 统一双路径、前台线程隔离（unbounded channel 解 !Send）、工具统一抽象（AnyAgentTool）、ACP 外部 crate 做开放生态、可选能力 trait（opt-in）、Extension→MCP 注册链（4 层解耦）、Session 持久化（ThreadStore + SQLite）、工具权限审批流、子 Agent 受控编排、ACP 调试面板
- 每个 crate 的存在理由分析 + 模块间依赖图 + "可以更少吗"分析
- 关联 [[zed-agent-architecture]]、[[zed]]、[[acp-protocol]]、[[multica-acp-integration]]

## 2026-05-22 create | entities/kagent.md
- 新增 Kagent — Kubernetes 原生 AI Agent 框架深度研究（源自 ~/Projects/kagent 源码研究）
- 覆盖：项目定位（K8s-native Agent 管理）、四组件架构（Controller/HTTP Server/UI/Engine）、8 个 CRD 资源模型（Agent/ModelConfig/ToolServer/RemoteMCPServer/AgentHarness/SandboxAgent/Memory）、Agent 创建→运行→对话完整数据流、多运行时支持（Python ADK/CrewAI/LangGraph/OpenAI/Go ADK）、Go workspace + Python UV workspace + Next.js 16 UI 技术栈、Helm Charts 部署体系、跨命名空间安全模型（Gateway API 模式）、设计决策与权衡、活跃开发方向（Memory/MCP/OIDC/Podman）、与 Langflow/AutoGen 竞品对比
- 关联 [[adk-python]]、[[a2a-protocol]]、[[superpowers]]、[[context-mode]]、[[heuristic-learning]]

## 2026-05-22 create | comparisons/kubernetes-agent-platforms.md
- 新增 Kubernetes 原生 AI Agent 管理平台竞品对比（Exa 神经搜索 + GitHub 调研）
- 覆盖：5 个直接竞品（Kagenti/Agent Sandbox/AgentField/KAOS/EdgeCore）+ 4 个生态项目（kubectl-ai/KAITO/kmcp/Kubeflow）
- 核心发现：Kagenti (Red Hat) 最直接竞品、Agent Sandbox (k8s-sigs) 可能成为底层标准、AgentField 增速最快
- 功能矩阵对比（CRD/MCP/A2A/多运行时/UI/Helm/Auth/沙箱/记忆）
- 战略分析：kagent 优势（CNCF+协议最广+多运行时）与风险（标准化可能被 k8s-sigs 主导）
- 关联 [[kagent]]、[[adk-python]]、[[a2a-protocol]]、[[superpowers]]、[[context-mode]]

## 2026-05-25 create | entities/orloj.md
- 新增 Orloj — 多 Agent 系统全栈平台深度研究（源自 ~/Projects/orloj 源码）
- 覆盖：产品定位（"Agents are infrastructure"、Kubernetes for AI Agents）、8 层 Agent Stack 架构、核心数据流（声明→协调→调度→认领→执行→治理→观察→扩展）、技术栈（Go 1.26 + Postgres + NATS JetStream + K8s controller-runtime + OTel）、8 个 CRD 资源、18 个 REST API 端点域、A2A 协议互操作、K8s 深度集成（CRD Sync Operator / K8s Agent 执行 / K8s Tool 隔离）、治理审批系统、6 个二进制组件、项目结构、设计决策与权衡、版本历程
- 关联 [[kagent]]、[[a2a-protocol]]、[[temporal]]

## 2026-05-24 create | concepts/yitang-ai-tools-workflow-ama.md
- 新增一堂 AMA 直播学习笔记（飞书 wiki API 提取）
- 于陆解答 160+ 学员 AI 工具×工作流问题，五大方向：工具使用、工作流搭建、场景赋能、个人定位、学习路径
- 重点标注：龙虾/Hermes/Coze/N8N 工具对比、三层架构派兵布阵、Skill 生命周期、人在环方法论
- 来源：https://yitanger.feishu.cn/wiki/S8Z7wLa5eiPwN6kTGTac7kcmned
- 关联 [[ai-design-fundamentals-yitang]]、[[superpowers]]、[[skill-system]]、[[acp-protocol]]

## 2026-05-24 create | concepts/yitang-problem-os.md
- 新增一堂拆书会第203期学习笔记（yitang.top fs-doc 提取，Playwright + Vision OCR）
- 讲师国帅，拆解 ESR《提问的智慧》，提出 Problem OS 五引擎方法论
- 三部分结构：定位（四层能力栈）→ 拆解（五引擎：注意力交易/问题工程化/选对场合/信用管理/可回答性设计）→ 升级（AI时代五引擎对照）
- 来源：https://yitang.top/fs-doc/a7fa61e6332820652098cccd446b270b/LsicdO405oaigzxHR9LcpUIgnOb
- 关联 [[yitang-ai-tools-workflow-ama]]、[[superpowers]]、[[prompt-engineering]]、[[heuristic-learning]]

## 2026-05-25 create | concepts/orloj-documentation-system.md
- 新增 Orloj 文档管理体系深度分析（源自 ~/Projects/orloj/docs/ 源码研究）
- 覆盖：Vocs v1.4.1 文档站框架（基于 Vite）、5 顶级导航 + 50+ 页面、完整侧边栏树（5 层深度 collapsed:false）、文档类型分层（入口/Getting Started/Concepts/Guides/Deploy/Operations/Reference）、Guide 渐进式设计（5min→WASM）、Concept 页面标准模式（定义→原因→原理→Schema→关系→示例）、API 文档策略（OpenAPI 3.1 + Redocly lint + CI 验证）、部署文档与参考配置分离（pages/ vs design/）、5 个设计亮点
- 对比：与 [[zed-documentation-system]]（mdBook+品牌评分卡）和 [[temporal]]（Docusaurus）的文档体系差异
- 关联 [[orloj]]、[[zed-documentation-system]]、[[temporal]]

## 2026-05-25 create | concepts/kagent-documentation-system.md
- 新增 Kagent 文档体系深度分析（源自 ~/Projects/kagent 源码研究）
- 覆盖：6 层文档体系（L0-L5）、L3 架构深度文档 6 篇详解（CRDs/Data Flow/HITL/Prompt Templates/A2A Subagents/Controller Reconciliation）、EP 增强提案（KEP 模式 3 篇）、CLAUDE.md + AI Skills 独特层、GitHub 治理（3 Issue 模板 + 10 CI 工作流）、设计决策分析（7 好做法 + 7 改进建议）
- 核心发现：CLAUDE.md + `.claude/skills/` 是开源项目中首次看到的"AI Agent 原生文档层"；文档"给开发者写的"多于"给用户写的"
- 关联 [[kagent]]、[[zed-documentation-system]]、[[adk-python]]、[[a2a-protocol]]、[[superpowers]]、[[context-mode]]

## 2026-05-26 create | concepts/kagent-agent-harness.md
- 新增 Kagent AgentHarness 概念深度解析（源自 ~/Projects/kagent 源码研究）
- 覆盖：三种 Agent 资源对比表（Agent/AgentHarness/SandboxAgent）、AgentHarness CRD Spec 详解（backend/image/env/network/modelConfigRef/channels）、Controller 协调流程（Finalizer→Backend查找→EnsureAgentHarness→Post-Ready Bootstrap→10s requeue）、OpenShell gRPC 后端交互（CreateSandbox/GetSandbox/DeleteSandbox/ExecSandbox streaming）、与 Agent Sandbox 的关系对比、实际使用场景（开发环境/带 Telegram 的运维环境）
- 核心发现：AgentHarness 不是 Agent 的替代品或前身，而是平行的资源类型——Agent 提供智能，AgentHarness 提供远程执行环境。通过外部后端（OpenClaw/NemoClaw）创建可 SSH/exec 的 VM，不在 K8s 集群内运行任何工作负载
- 关联 [[kagent]]、[[kagent-crd-limitations]]、[[agent-sandbox]]、[[kubernetes-crd]]

## 2026-05-26 create | concepts/kubernetes-crd.md
- 新增 Kubernetes CRD (Custom Resource Definition) 深度技术参考
- 覆盖：核心概念（CRD→CR→Controller 三角）、GVK/GVR 关系、CRD 完整结构（group/scope/names/versions/schema/subresources）、OpenAPI v3 验证 + CEL 跨字段规则 + Validation Ratcheting、Finalizer 终结器、Status 子资源、多版本 Conversion Webhook、AdditionalPrinterColumns、Field Selectors (v1.32+)、Scale 子资源、CRD vs ConfigMap vs Aggregated API 对比、Operator Pattern + Reconcile Loop、Kubebuilder 工具链 + Markers 注解、设计最佳实践（API 设计/版本管理/安全）
- 来源: K8s 官方文档 + Kubebuilder Book
- 关联 [[kagent]]、[[kagent-crd-limitations]]、[[agent-sandbox]]、[[orloj]]、[[kubernetes-agent-platforms]]

## 2026-05-26 create | entities/agent-sandbox.md
- 新增 Agent Sandbox (kubernetes-sigs) 深度研究（源自 K8s 官方博客 + GitHub 源码）
- 覆盖：项目定位（SIG Apps 官方 Agent 运行时基础设施）、Sandbox CRD 详解（podTemplate + PVC + replicas 0/1 + lifecycle）、4 个 CRD（Sandbox/SandboxTemplate/SandboxClaim/SandboxWarmPool）、与 Deployment/StatefulSet 对比、Python SDK 4 种连接模式、核心设计决策（安全隔离/生命周期/稳定身份）、与 kagent 的互补关系（基础设施层 vs 应用层）、kagent 可学的 6 个特性、2026 Roadmap（含 kAgent 集成）
- 核心发现：Agent Sandbox 是 kagent 的互补项目而非竞争者，解决"怎么安全跑 Agent 进程"，kagent 解决"怎么定义 Agent 行为"。Roadmap 明确列出 "Integration with kAgent"
- 关联 [[kagent]]、[[kagent-crd-limitations]]、[[kubernetes-agent-platforms]]、[[a2a-protocol]]、[[orloj]]

## 2026-05-26 create | concepts/kagent-crd-limitations.md
- 新增 Kagent CRD 能力边界深度分析（源自 ~/Projects/kagent 源码研究）
- 覆盖：CRD 覆盖度评估（8 Provider / Agent 配置 / 部署控制）、框架级能力裁剪（OpenAI handoff/CrewAI 协作/LangGraph 状态图全部丢失）、工具类型限制（只有 MCP + Agent）、数量硬限制（20 tools）、翻译层信息损失（5 类字段被忽略/简化）、BYO 逃生舱口分析、设计权衡（有意 vs 疏忽）、5 项演进方向
- 核心结论：CRD 确实阉割了框架能力，但这是有意的架构权衡（统一抽象层 + 声明式运维 + 协议标准化）。最关键差距是缺少多 Agent 编排的 CRD 表达
- 关联 [[kagent]]、[[kagent-documentation-system]]、[[adk-python]]、[[a2a-protocol]]、[[orloj]]

## 2026-05-26 create | entities/swarmclaw.md
- 新增 SwarmClaw 项目深度研究（源自 ~/Projects/swarmclaw/ 源码分析）
- 覆盖：技术栈（Next.js standalone + Electron + better-sqlite3）、Chat 执行管线四层处理（去重/合并/抢占/锁）、Provider 注册表（23+ LLM，OpenAI 兼容封装模式）、12+ Connector 连接器体系、Agent 编排三层模型（委派/蜂群/子代理）、Mission 自主目标驱动运行（四维预算强制）、终端工具边界（memory_write/durable_wait/context_compaction）、关键设计决策（hmrSingleton/setIfChanged/saveCollection 守卫/balanced-brace walker）、6 种部署模式、UX 哲学（渐进式披露/智能默认值）
- 关联 [[openhuman-architecture]]、[[multica]]、[[a2a-protocol]]、[[ruflo]]、[[acp-protocol]]

## 2026-05-27 create | entities/openshell.md
- 新增 OpenShell — NVIDIA 开源 AI Agent 安全沙箱平台深度研究（源自 ~/Projects/OpenShell 源码研究）
- 覆盖：整体架构（CLI + Gateway 控制平面 + Supervisor 数据平面）、16 crate Rust workspace（~166K LOC）、5 层隔离（Landlock + seccomp + namespace + OPA 策略代理 + 进程降权）、4 计算驱动（Docker/Podman/K8s/libkrun microVM）、Z3 SMT 策略形式化验证、OCSF v1.7.0 结构化安全日志（7 种事件类型）、Protobuf 对象存储（SQLite/Postgres）、gRPC + HTTP 协议、Helm/K8s 部署、Agent-First 开发流程（16 个技能）、26 个 CI workflow、设计权衡 7 项
- 关联 [[kagent]]、[[agent-sandbox]]、[[a2a-protocol]]、[[kubernetes-crd]]、[[agentic-rag]]、[[context-mode]]、[[temporal]]

## 2026-05-29 create | entities/ecc.md
- 新增 ECC (Everything Claude Code) 项目研究（源自 https://github.com/affaan-m/ECC）
- 覆盖：197K⭐ 跨 harness AI 代理优化系统，63 agents + 249 skills + 79 commands，支持 Claude Code/Codex/Cursor/OpenCode/Gemini/Zed/GitHub Copilot；12+ 语言生态（TS/Python/Go/Java/Rust/C++/Kotlin/Swift/Perl/PHP）；分层架构（agents → skills → hooks → rules → MCP configs）；版本演进 v1.2→v2.0.0-rc.1；Rust 控制平面原型 ecc2/；商业化路径（ECC Tools Pro/Enterprise）；核心贡献者 affaan-m（1423 commits）
- 关联 [[gstack]]、[[ruflo]]、[[kagent]]、[[swarmclaw]]、[[codegraph]]

## 2026-05-29 move | concepts/superpowers.md → entities/superpowers.md
- 将 superpowers 从 concepts/ 移至 entities/（具体项目，非抽象概念）
- 更新 frontmatter type: concept → entity
- 更新 index.md 条目位置
- 关联 [[ecc]]、[[codegraph]]、[[context-mode]]

## 2026-05-29 create | concepts/claude-code-workflow.md
- 新增 Claude Code Workflow 概念研究（源自多源综合研究）
- 覆盖：确定性多 agent 编排引擎定位、JS 脚本语法（export const meta + phase/pipeline/parallel/agent）、五大编排模式（对抗性验证/评审团/循环收敛/多模态扫描/完整性批评）、Pipeline vs Parallel 选择原则、agent() 选项与约束限制、调用方式（内联/命名/脚本文件）、实际案例（Boris Cherny 5并行会话/Mae Capozzi 6阶段编排器/Steve Yegge Gas Town 20-30并行）、AI编码8阶段成熟度模型、Cache与成本优化策略
- 关联 [[ecc]]、[[codegraph]]、[[context-mode]]、[[a2a-protocol]]、[[acp-protocol]]、[[agentic-rag]]

## 2026-05-31
- **yitang-huazong-ama-cost-ai-landing.md** — 花总AMA商业突破大航海学习笔记（concepts/）。来源：飞书Wiki API提取→整理。关联：[[yitang-ai-tools-workflow-ama]]、[[oscar-research-methodology]]

- **yitang-ai-data-first-lesson.md** — 一堂AI数据第一课（Live251）学习笔记（concepts/）。来源：yitang.top Playwright截图+Vision OCR→整理。核心：ADAPTED 6+1模型。关联：[[yitang-huazong-ama-cost-ai-landing]]、[[yitang-ai-tools-workflow-ama]]

## 2026-06-01
- **archon.md** — Archon 开源 AI 编码确定性编排平台深度研究（entities/）。来源：~/Projects/Archon 源码分析（CLAUDE.md + 包结构 + 接口定义 + 数据库 schema + 变更日志）。覆盖：11 包 monorepo 依赖图、4 个核心接口（IAgentProvider/IPlatformAdapter/IWorkflowStore/IIsolationStore）、DAG 工作流引擎（6 种节点类型）、11 张数据库表、5 个平台适配器、3 个 AI Provider（Claude/Codex/Pi）、Git Worktree 原生隔离、设计哲学（KISS/YAGNI/Fail Fast）。v0.4.1，~157K 行 TypeScript，MIT 协议。
- 关联 [[claude-code-workflow]]、[[temporal]]、[[codegraph]]、[[slack]]、[[kagent]]

- **chatdev.md** — ChatDev 2.0 (DevAll) 零代码多 Agent 编排平台深度研究（entities/）。来源：~/Projects/ChatDev 源码研究（README + 目录结构 + 核心模块 + YAML 工作流 + 依赖配置）。覆盖：v1.0→v2.0 演进（虚拟软件公司→零代码平台）、7 层架构（Vue Console → FastAPI → Graph Engine → Node Executor → Agent Capabilities → Edge Layer → Config）、10 步数据流、7 种 Node Executor（agent/python/literal/subgraph/human/loop/passthrough）、3 种执行策略（DAG/Cycle/MajorityVote）、45+ 预置 YAML 工作流、分层记忆系统（4 后端）、MCP 工具集成、与 [[archon]]/[[agno]]/[[ruflo]] 横向对比、6 项设计权衡。Python 3.12 + FastAPI + Vue 3，清华 OpenBMB 团队，Apache-2.0。
- 关联 [[archon]]、[[claude-code-workflow]]、[[temporal]]、[[agno]]、[[ruflo]]、[[kagent]]、[[heuristic-learning]]

| 2026-06-02 | ai-workflow-landscape + 19 entities | AI Workflow 开源项目全景调研：20 项目四类对比，新增 langchain/llama-index/crew-ai/auto-gen/dify/flowise/langflow/n8n/fast-gpt/apache-airflow/prefect/dagster/kestra/argo-workflows/kubeflow/mlflow/metaflow/flyte/zenml | [[ai-workflow-landscape]] |
## 2026-06-03 10:46 — AI Workflow 实体扩展

- **操作**: 将 19 个 AI Workflow 实体从浅层摘要扩展为详细文档
- **文件**: entities/langchain.md, llama-index.md, crew-ai.md, auto-gen.md, dify.md, flowise.md, langflow.md, n8n.md, fast-gpt.md, apache-airflow.md, prefect.md, dagster.md, kestra.md, argo-workflows.md, kubeflow.md, mlflow.md, metaflow.md, flyte.md, zenml.md
- **详细度**: 平均 285 行 / 9KB，含架构图、核心表、代码结构、设计决策、开发命令、竞品对比
- **wikilinks**: 每个实体至少 4 个出链
- **总内容**: 168.6 KB

## 2026-06-03 10:55 — AI Workflow 深度对比分析

- **操作**: 创建深度对比分析文章
- **文件**: comparisons/ai-workflow-deep-comparison.md
- **内容**: 20 个 AI Workflow 开源项目的架构哲学、设计权衡与选型逻辑
- **结构**: 四层架构栈 → 三个根本分歧 → 六大核心维度 → 五组竞品对比 → 三种组合架构 → 趋势判断 → 选型决策树 → 综合评分矩阵
- **长度**: ~30KB，~750 行
- **关联**: [[ai-workflow-landscape]]（全景速查版）

## 2026-06-03 11:30 — Langfuse 实体创建

- **操作**: 创建 Langfuse 实体文件
- **文件**: entities/langfuse.md
- **内容**: 开源 LLM 工程平台深度分析（Tracing、Prompt 管理、评估系统、数据集、50+集成、部署方式、LangSmith 竞品对比）
- **长度**: ~470 行，16KB
- **关联**: [[langchain]], [[llama-index]], [[mlflow]], [[dify]]

## 2026-06-07 — 一堂课程学习（第5-6节）

- **kecheng-to-ai-tool.md** — 半肥猫「把课程变成AI工具」学习笔记（concepts/）。来源：飞书Wiki API提取。五步闭环+9阶段SOP。关联：[[oscar-research-methodology]]
- **content-growth-loop.md** — 半肥猫「内容增长闭环」学习笔记（concepts/）。来源：飞书Wiki API提取。五步思考模型。关联：[[kecheng-to-ai-tool]]
- **geo-brand-foundation.md** — 堃堃「GEO品牌地基搭建」学习笔记（concepts/）。来源：飞书Wiki API提取。七步框架+FAQ/Schema。关联：[[content-growth-loop]]
- **experience-extraction-agent.md** — Noah「Coco经验萃取Agent」学习笔记（concepts/）。来源：飞书Wiki API提取。六步萃取+三层翻译+五类异常。关联：[[geo-brand-foundation]]
- **ai-short-drama-workflow.md** — 李守彬「AI短剧/漫剧工作流封装工具市场分析」学习笔记（concepts/）。来源：飞书Wiki API提取。三类场景盘点+真/伪空白判断+端到端AI导演智能体。关联：[[kecheng-to-ai-tool]]、[[oscar-research-methodology]]
- **stripe-hosted-checkout.md** — Stripe Hosted Checkout 深度研究（entities/）。来源：Web调研。独立开发者最佳支付方案。关联：[[tanzhen]]

## 2026-06-03 18:00 — CC Workflow Studio 实体创建

- **操作**: 创建 CC Workflow Studio 实体文件
- **文件**: entities/cc-wf-studio.md
- **内容**: AI Agent 工作流可视化编辑器深度研究（源自 ~/Projects/cc-wf-studio 源码 + CodeGraph 索引 + README + CLAUDE.md）
- **覆盖**: pnpm monorepo 4 包架构（core/CLI/MCP/VSCode extension）、13 种 WorkflowNode 类型、Workflow 数据模型（schemaVersion 1.0–1.2）、React Flow 可视化画布 + Edit/Overview 双模式、8 种 AI 编码 Agent 导出格式（Claude Code/Copilot/Codex/Gemini/Cursor/Roo/Antigravity）、6 个 MCP 工具（get_workflow/apply_workflow/list_agents 等）、Slack 集成（OAuth + 深链接导入）、技术栈（TypeScript 5.3 + React 18.2 + Zustand + Radix UI + Vite）、3 条数据流（Save/AI Edit/Export）、7 项设计决策、与 [[n8n]]/[[langflow]]/[[ruflo]] 横向对比
- **代码规模**: 47,700 LoC / 302 文件 / 3,699 节点 / 9,604 边
- **许可**: AGPL-3.0（扩展）+ MIT（库）
- **关联**: [[claude-code-workflow]], [[ecc]], [[ruflo]], [[n8n]], [[langflow]], [[context-mode]]

## 2026-07-06 update | concepts/langflow-architecture.md

- **操作**: 更新 Langflow 架构分析，补充 2026-07 源码演进（非新建，避免重复）
- **文件**: concepts/langflow-architecture.md（updated 2026-05-15 → 2026-07-06）
- **新增内容**: 新增第 0 节"架构演进"，记录 7 大变化——
  1. **内核外化**：`lfx` 成为真正的执行内核，`backend/base/langflow/graph/` 退化为 re-export shim（全文引用）
  2. **服务工厂反射 DI**：`ServiceFactory` 用 `get_type_hints(create)` 自动推断依赖，签名即配置
  3. **三通道可插拔注册**：配置文件 > 装饰器 > entry points，优先级与场景表
  4. **RBAC 四阶段**：`BaseAuthorizationService` 抽象 + 四元组请求模型 + Phase 3 share-aware fetch（`supports_cross_user_fetch` 分支 + `deny_to_404`）+ Phase 4 审计 API + foundations 迁移种子三角色
  5. **数据驱动图调度**：`RunnableVerticesManager` 四集合动态推进，支持 cycle/分支/续跑，非静态 DAG
  6. **多执行后端**：v2 Workflow API（sync/stream/background）+ langflow-stepflow（JSON→YAML 翻译）
  7. **SDK 与 Bundle**：`langflow_sdk` 同步/异步 HTTP 客户端 + `bundles/` 重依赖拆包
- **技术债记录**: `deps.py` get_service 懒注册 workaround、FastAPI `eval_str=True` 强制 import 外置
- **关联**: [[opensource-project-practices-from-langflow]]、[[opensource-project-practices-from-temporal]]、[[ai-workflow-landscape]]、[[langflow]]

## 2026-07-06 03:15 — LobeChat 多智能体协作架构概念创建

- **操作**: 创建 LobeChat 多智能体协作架构概念文件
- **文件**: concepts/lobechat-multi-agent-architecture.md
- **内容**: LobeChat 多智能体协作深度分析（源自 /home/rowan/Projects/lobehub 本地源码 + CodeGraph + context-mode 批量探索）
- **覆盖**: 三层 Plan→Execute 循环（单 Agent / 多 Agent 自相似）、GroupOrchestrationRuntime 三角色架构（Supervisor 状态机 + Executor + Runtime）、确定性状态机决策逻辑（init→call_supervisor→speak/broadcast/delegate/execute_task/finish）、工具即协作触发器（stop:true + afterCompletion 回调解耦）、三种执行后端（client/gateway/hetero 统一抽象 + selectRuntimeType 集中路由）、异构执行器（Claude Code/Codex CLI + 6 种 auth 失败识别 + device/sandbox/local 目标）、三种用户入口（callSubAgent/callAgent/@agent 统一 AgentInvocationIntent）、前端协作 UI（AssistantGroup/AgentTasks/metadata.isSupervisor）、可观测性栈（tracing/signal/audit/subagentMetrics）、tagged union 类型驱动、与 CrewAI/AutoGen/LangGraph 横向对比
- **关键洞察**: LLM 不确定性隔离在工具调用层，编排逻辑确定性可测；Group Orchestration 把 Agent 当 Executor 复用而非另造体系
- **长度**: ~12KB，~280 行
- **关联**: [[lobechat-architecture]], [[lobechat-highlights]], [[opensource-practices-from-lobechat]], [[e2e-practices-from-lobechat]], [[crew-ai]], [[auto-gen]], [[langchain]], [[claude-code-workflow]], [[acp-protocol]], [[a2a-protocol]]

## 2026-07-07 — Flowise 技术架构深度调研

- **操作**: 创建 Flowise 技术架构概念页 + 更新 Flowise 实体页
- **文件**:
  - 新建 `concepts/flowise-architecture.md`（~24KB，~530 行）
  - 更新 `entities/flowise.md`（修正过时信息：多租户/部署/对比表，加交叉链接）
  - 更新 `index.md`（新增条目，页数 116→117，日期更新）
- **数据源**: `~/Projects/Flowise`（v3.1.3，commit bb773ffa，2026-07 拉取）一手源码
- **覆盖**: monorepo 六包组织（pnpm+turbo）、278 节点 / 25 类的文件系统动态注册机制（`module.exports={nodeClass}`，零装饰器）、INode 契约（inputs/init/run + baseClasses 类型系统 + loadMethods 异步选项）、**自研 BFS 图解释器**（constructGraphs 邻接表 + buildFlow 逐节点 require+init+resolveVariables，与 Langflow 编译型 Runnable 的关键分野）、executeFlow 五步流水线、buildAgentGraph（LangGraph 式 sequential agents）、TypeORM 四库 + 23 实体、enterprise 子模块多租户（Org/Workspace/RBAC/SSO）、BullMQ 三队列 + Web/Worker 分离 + Redis pub/sub SSE 中继、OpenTelemetry + Arize/Phoenix/Opik 可观测、MCP 双向（server+client）、Agent 编排三层演进、agentflow/observe 可嵌入 SDK 包、与 Langflow/Dify 六维对比表、11 条可借鉴工程实践
- **关键洞察**:
  1. Flowise 不编译图成单个 Runnable，而是**逐节点 init() 实例化 + 终点 run() 触发执行**——换来自中断/逐节点观测/Loop/Condition 控制流能力
  2. 节点注册靠**文件系统递归扫描 + 动态 require**，加节点零改框架，撑起 278 内置 + Marketplace 社区节点
  3. baseClasses 字符串数组即画布类型系统，判连线合法性
  4. 企业能力独立成包，开源核心保持单租户简单
- **修正**: entities/flowise.md 原写「无多租户」「单进程不依赖 Redis」「生产级功能较少」——v3.1.3 实际已有企业多租户、BullMQ 可选队列、MCP/Agent/评估等生产级能力，已更新
- **关联**: [[flowise]], [[langflow-architecture]], [[langflow]], [[dify]], [[langchain]], [[lobechat-architecture]], [[ai-workflow-landscape]]

## 2026-07-11 — 一堂落地之夜第255场（C×D 实战循环）

- **yitang-cd-loop.md** — 一堂「落地之夜第六场」学习笔记（concepts/）。来源：yitang.top fs-doc Playwright 抓取 + 累积式正文提取（解决飞书文档虚拟化导致正文不全）。核心：业务公式(C)找战场 × 转化率(D)打节点的循环方法论（D打不动→退回C重找参数→回D打穿），配三个操盘手复盘——叶文彬·射箭馆（四关模型16字口诀/回流礼品卡/七环裂变乘法/科学型组织四步）、董原·少儿舞蹈学校（续班率从「相关当因果」的坑→业务公式拆出新生×新老师分层参数）、谢泽丰·服装店（线下数人头建数据闭环→创新参数「二次试穿」转化率11%→18%→Magic Number音量80→假设驱动管理）。含可迁移 Checklist 与 YAI 两个教练工具。
- **raw/yitang/落地之夜第255场-原文整理.md** — 抓取到的干净全文（约 5.8 万字，176KB）。
- 关联 [[yitang-business-formula]]、[[yitang-dual-triangle]]、[[yitang-ai-data-first-lesson]]、[[raw/yitang/落地之夜第255场-原文整理]]

---

## 远程历史条目（origin/main）

## 2026-06-14 create | concepts/skill-self-evolution.md
- **操作**: 创建 Skill 自进化闭环概念页
- **文件**: concepts/skill-self-evolution.md
- **内容**: darwin-skill × skill-evolver × EmbodiSkill 三件套互优化方法论，4轮迭代实验数据，达尔文进化论类比，Hermes Agent 实践指南
- **来源**: KK大叔「大叔笔记」公众号文章
- **关键论文**: SkillEvolver (arXiv:2605.10500)、SkillLens (arXiv:2605.23899)、EmbodiSkill (arXiv:2605.10332)
- **安装**: 三个 skill 已安装到 ~/.hermes/skills/
- **关联**: [[heuristic-learning]], [[agent-world]], [[humanizer-skill]]

---

## 2026-06-14 · yitang-advanced-modeling
- **操作**: 创建一堂高阶建模第一课概念页
- **文件**: concepts/yitang-advanced-modeling.md
- **内容**: Live253 Truman主讲，三阶建模体系（流程建模60分→抽象建模75分→本质提炼85分），千人广场模型，六步建模工作流，知识萃取可靠度四层，十年爬山地图L1-L6段位，AI辅助建模5步法
- **来源**: [yitang.top 飞书文档](https://yitang.top/fs-doc/e74e650889247b8c40bfdc91b20fb13d/JbGbdA4fFoEuEMxP8aecnUZGnfE)
- **关联**: [[oscar-research-methodology]], [[skill-self-evolution]], [[experience-extraction-agent]], [[yitang-ai-data-first-lesson]]

---

## 2026-06-15 · yitang-business-formula
- **操作**: 创建一堂业务公式拆解概念页
- **文件**: concepts/yitang-business-formula.md
- **内容**: 孔源主讲，业务公式三个条件（看得清/想得透/做得准）、四个认知突破（不细分/不考虑数字/逻辑混乱/没数据埋点）、参数冰山L1-L6（科目→抓手→本质洞察）、三个核心技巧（先切分+再转化 / + vs×运算符号 / 相关≠因果）、单次成交型vs持续复购型业务分类、定性参数→可定量行为指标拆解模板
- **来源**: [飞书Wiki](https://yitanger.feishu.cn/wiki/BZgNw23zQiiYzxkxOCxceLxLndg)
- **关联**: [[yitang-advanced-modeling]], [[roi-decision-framework]]

---

## 2026-07-04 · leaferjs
- **操作**: 创建 LeaferJS entity 页
- **文件**: entities/leaferjs.md
- **内容**: 国产开源 Canvas 2D 渲染引擎 + UI 框架（1.0 于 2024 发布），核心特性（场景树/分层渲染/脏矩形 partRender/虚拟化/内置交互编辑器/跨平台/TS 原生），核心包对比（leafer 全量 / leafer-ui 核心 70KB / leafer-draw 仅绘图），关键概念（Leafer 单画布 / App 应用管理 / @leafer-in/* 插件），快速上手（npm + 最小可拖拽示例），与 PixiJS/Konva/Fabric 横向选型对比，学习路径
- **来源**: [官网](https://www.leaferjs.com/), [GitHub](https://github.com/leaferjs/leafer-ui), [1.0 发布](https://juejin.cn/post/7389651690306355241), [局部渲染解析](https://juejin.cn/post/7256386855721074747)
- **关联**: [[design-as-code]], [[design-md-spec]], [[awesome-design-md]]

---

## 2026-07-04 · openmontage
- **操作**: 创建 OpenMontage entity 页
- **文件**: entities/openmontage.md
- **内容**: 世界首个开源 Agentic 视频生产系统（calesthio/OpenMontage，AGPL-3.0，32k+ stars，2026-03 创建）。核心理念「Agent-First 无代码编排器，AI 编程助手即编排器」；12 条流水线（research→proposal→script→scene_plan→assets→edit→compose）；三层知识架构（tools/pipeline_defs "存在什么" + skills "怎么用" + .agents/skills "原理是啥"）；Backlot 活故事板（真实审批闸门 + 回放）；质量门禁（Delivery Promise / 预合成校验 / 渲染后自审 / 7 维 scored selector / 预算治理）；Provider 生态（视频 14 家 + 图片 10 家 + TTS 4 家 + 音乐 + Remotion/HyperFrames 合成），零 Key 也能出真视频（Piper + 免费素材 + CLIP 检索纪录片）；与 Agent Skill 范式关系
- **来源**: [GitHub](https://github.com/calesthio/OpenMontage), [AGENT_GUIDE](https://github.com/calesthio/OpenMontage/blob/main/AGENT_GUIDE.md), [ARCHITECTURE](https://github.com/calesthio/OpenMontage/blob/main/docs/ARCHITECTURE.md)
- **关联**: [[leaferjs]], [[design-as-code]], [[awesome-design-md]]

---

## 2026-07-04 · ai-job-search
- **操作**: 创建 ai-job-search entity 页
- **文件**: entities/ai-job-search.md
- **内容**: MadsLorentzen/ai-job-search（3.4k Star，TypeScript + Claude Code + LaTeX + Bun），把求职编码成 /setup → /scrape → /apply 命令流水线。/apply 7 步：解析→匹配评估→LaTeX 起草→独立审阅→修改→编译+视觉检查→呈现。三大差异化：① PDF 视觉验证循环（编译→Claude 读渲染页→改 LaTeX→重编译，循环到完美）② 起草-审阅双代理（独立审阅无思维惯性，草稿内联传递省 token）③ 相关性加权简历删减（相关性×独特性×求职信支撑三维度评分）。其他命令 /expand（扫 GitHub/Kaggle 补画像）/upskill（技能差距热力图+学习计划）/reset。作为 Agent Skill 范式与 OpenMontage 个人 vs 生产场景对偶
- **来源**: [GitHub](https://github.com/MadsLorentzen/ai-job-search), [微信公众号](https://mp.weixin.qq.com/s/9PZeMQpvdIJn6XOU-nnFjA)
- **关联**: [[openmontage]], [[leaferjs]], [[design-as-code]]

---

## 2026-07-04 · yitang-dual-triangle
- **操作**: 创建一堂双三角 concept 页 + 原始学习笔记
- **文件**: concepts/yitang-dual-triangle.md, raw/yitang/一堂双三角-学习笔记.md
- **内容**: 一堂Live254《重新理解AI双三角》。时隔八年第二次公司级背书（上一次 2018 创业五步法）。五步推导：人类三角（审美/体系/创造力）× AI三角（场景/数据/基本功）→ 整合成双三角 → 飞轮 → AI原生本质。关键论断"AI原生是结果不是因，双三角才是科学内核"（类比"年入千万是结果，五步法才是因"）。三阶六变落地场景：X光（拆解）/心法（口喷）/画布（筹备）/拼图（分工）/地图（训练）/底牌（战略）。十年爬山地图 L1-L5。Before/After 心态转变（AI PPT 案例：试遍 Gamma/SlideV/NotebookLM 都放弃 → 自建 Hermes + Feishu2Slide，3 人 + 10 Agent 跑 1000 页）。Feature 思维 vs Skill 思维预告。一堂版 FDE 设想。抓取方式：复用 browser-data Cookie + Playwright 全量截图（66 张）+ macOS Vision OCR（65780 字）
- **来源**: [直播Live第254场](https://yitang.top/fs-doc/5aa0fe3427204946260cd88f38ed2bf7/NJbRdK0gfo6MQhx3uKjcZYchn9g)
- **关联**: [[yitang-advanced-modeling]], [[roi-decision-framework]], [[yitang-ai-data-first-lesson]]

---

## 2026-07-21 · agentspace
- **操作**: 创建 AgentSpace entity 页（深度学习本机 ~/Projects/AgentSpace 源码）
- **文件**: entities/agentspace.md
- **内容**: 开源 agent-native 协作 workspace（TS monorepo + PG，Apache-2.0）。核心理念「Agent 是员工不是工具」——数字员工有 identity/owner/skills/knowledge，可在组织内招募/共享/转移/审计。四大能力：调度（AgentRouter 归一 8 harness：Claude Code/Codex/Antigravity/OpenCode/OpenClaw/Hermes/Gemini/NanoBot）、能力共享（Digital Employee Board）、多 Agent 协作（频道/inbox/任务看板/runtime 产物）、治理（权限 control plane + TabTabTab 审批 + 三层预算 + audit_log）。架构 5 包 2 app：apps/web(Next.js 16 + React 19 Server Actions)、apps/cli(agent-space CLI + openagent-persona ed25519 签名)、@agent-space/domain(纯类型 runtime-agnostic)、@agent-space/db(PG schema v23 ~60 表 + schema-lock)、@agent-space/services(~40 领域服务)、agent-space-daemon(远端执行 + agent-router 子包)、@agent-space/sandbox(local+cube)。数据流：task queue(PG) → daemon poll → provider-runtime 组 AgentRouterRunRequest → spawn CLI → normalize JSONL events → runtime-output manifest + 统一 provider.* diagnostics → 写回 services/预算扣减/审批 bridge。7 大设计权衡：AgentRouter 是归一层非运行时(双路径技术债)、远端 daemon 解耦执行、domain 包 runtime-agnostic、PG-only + schema-lock、persona 默认脱敏、托管/自托管同源无功能差、治理优先于更聪明 chatbot。开源亮点：AgentRouter 跨 8 harness 统一执行契约 + 结构化 provider diagnostics + Digital Employee 一等公民 + OpenAgent persona-card 互操作(含 did:key) + 治理四件套全内置 + IM 集成治理不外泄(飞书已合并/Slack 测试) + TODO-as-design-log。对标 [[orloj]](架构表亲)/[[temporal]](queue 精神原型)/[[polos]](durable+HITL+沙箱)/[[kagent]]/[[multica]]/[[deer-flow]]
- **来源**: [~/Projects/AgentSpace 源码](~/Projects/AgentSpace), [README](~/Projects/AgentSpace/README.md), [packages/daemon/README](~/Projects/AgentSpace/packages/daemon/README.md)
- **关联**: [[orloj]], [[temporal]], [[polos]], [[kagent]], [[multica]], [[deer-flow]], [[zed-agent-architecture]]

## 2026-07-21 | 创建实体页 | entities/openbb.md

- 新增 OpenBB 开源金融数据平台学习笔记，涵盖产品矩阵、openbb-core 架构、安装使用、REST API / MCP Server、Extension 生态、标准化框架、OBBject 输出模型、本地环境状态与下一步建议。
- 关联：[[tanzhen]]、[[truth-verification-competitors]]、[[mcp-protocol]]、[[a2a-protocol]]

## 2026-08-03 · volcano
- **操作**: 创建 Volcano entity 页（深度学习本机 ~/Projects/volcano 源码）
- **文件**: entities/volcano.md
- **内容**: Kubernetes 原生批量调度系统（CNCF 孵化，基于 kube-batch 演进）。核心解决原生 kube-scheduler 缺乏 gang scheduling/队列权重/抢占回收的问题。架构 4 大组件：vc-scheduler（Session 周期调度 + Action 流水线 + Plugin 注入策略）、vc-controller-manager（job/podgroup/queue/jobflow/cronjob/gc/hypernode/sharding/colocation 等 15 控制器）、vc-webhook-manager（Job/PG/Queue CRD 准入）、vc-agent + vc-agent-scheduler + network-qos（节点侧 NUMA/网络QoS 上报）。10 类 CRD：Job/CronJob/JobFlow/JobTemplate（batch）、PodGroup/Queue（scheduling）、Command（bus）、NUMATopology/HyperNode/NodeShard/ColocationConfiguration。核心概念：PodGroup（minMember gang 全或无）、Queue（weight fair-share + hierarchy 多级队列）、Job（minAvailable + tasks + policies + plugins env/ssh/svc + maxRetry）、Session（每 1s 周期隔离快照）、Action+Plugin 正交框架（allocate/backfill/preempt/reclaim/gangpreempt/gangreclaim/shuffle × 28 plugin）、HyperNode/NodeShard/NUMATopology 拓扑亲和、Command 事件总线、ColocationConfiguration 混部。数据流：周期触发→Session.Open 快照→Plugins.OnSessionOpen 预计算→Actions 流水线（enqueue→allocate pipeline 预分配→backfill→preempt/reclaim/gang*→shuffle）→Plugins.OnSessionClose→Session.Close 绑定提交→Controller 反应（PodGroup/Job phase、policies 触发 RestartJob、maxRetry 计数）。持久化全走 etcd+CRD 无独立 DB，调度器状态在 cache 内存。Go 1.26 + Makefile + docker buildx + Helm chart。8 大设计权衡：独立调度器 vs kube-scheduler plugin（gang 决策需跨 Pod 视角）、Session 隔离 vs 长事务（1s 周期吞吐/延迟折中）、Action/Plugin 正交解耦（隐式耦合需 Tier 控制）、CRD 即状态层（etcd 限速靠 sharding 分片）、pipeline 预分配（吞吐换正确性）、混部优先 vs 专享（生产 AI 常关 overcommit）、CGO 插件可选（破坏静态链接默认不开）、生态集成靠 PodGroup 注解不 fork 上游。生态：Spark/Flink/Ray/TF/PyTorch/MPI/MindSpore/PaddlePaddle/Horovod + Argo/Kubeflow 分层组合
- **来源**: [~/Projects/volcano 源码](~/Projects/volcano), [GitHub](https://github.com/volcano-sh/volcano), [官网](https://volcano.sh), [docs/design/execution-flow.md](~/Projects/volcano/docs/design/execution-flow.md)
- **关联**: [[kubernetes-crd]], [[kagent]], [[argo-workflows]], [[kubeflow]], [[apache-airflow]], [[temporal]]

---

## 2026-08-19 · agency-agents
- **操作**: 创建 The Agency entity 页（深度学习本机 ~/Projects/agency-agents 源码）
- **文件**: entities/agency-agents.md
- **内容**: msitarzewski/agency-agents（MIT，2025-10 创建）：230+ 专业 AI Agent 人格库，17 个 divisions（engineering×58 / specialized×57 / marketing×36 含 14 个中国平台原生 agent…）。每个 agent = 带 YAML frontmatter 的 Markdown（人格/关键规则/可交付物模板/工作流/成功指标），lint 强制 name/description/color。核心工程：① convert.sh 一次编写 → 16 工具原生格式（codex TOML / cursor .mdc / SKILL.md / openclaw 工作区 / kimi YAML / roster 合并 / hermes 插件），tools.json 用 format/installKind/scope 三正交轴描述安装契约；② divisions.json + tools.json 双事实源 + CI 四处一致性门禁（check-divisions/check-tools）；③ check-agent-originality.sh 换皮查重——实体中立化 8 词 shingle 重叠，≥40% FAIL，现有库最差同对 ~1.5%；④ NEXUS 编排层（Full/Sprint/Micro 三模式 + 7 阶段 playbooks + MCP memory 版工作流 remember/recall/rollback 替代 copy-paste 交接）；⑤ OpenClaw 转换按章节标题抽 SOUL/body——章节即转换语义。与 [[agentspace]] 的运行期 AgentRouter 归一是编译期转换 vs 运行期归一两解法
- **来源**: [~/Projects/agency-agents 源码](~/Projects/agency-agents), [GitHub](https://github.com/msitarzewski/agency-agents), [agencyagents.app](https://agencyagents.app)
- **关联**: [[ecc]], [[gstack]], [[skill-architect-methodology]], [[agentspace]], [[caveman]], [[claude-code-game-studios]]

---

## 2026-08-20 · dagents-opensource-plan
- **操作**: 创建 Dagents 开源改造与发布计划 concept 页（基于全仓审计 + 六份开源实践笔记综合）
- **文件**: concepts/dagents-opensource-plan.md
- **内容**: Dagents（~/Projects/dagents，sendwealth/dagents，148 commits，Chat-First 异构 coding agent 平台：console→gateway→workflow→CLI agent）开源就绪审计与五阶段发布路线图。审计结论：底子好（CI 含 Postgres service + 并发取消、e2e + Mock LLM、docker-compose 全栈、双语 i18n、git 全历史无真实密钥——15 处模式命中均为测试 mock 占位符）；硬缺口五项（无 LICENSE、vendor/agentflow Apache-2.0 未随附协议文本与上游归属 FlowiseAI/Flowise、5 个跟踪文件含 /Users/rowan 个人路径 + CLAUDE.md 引用本地私有技能、无版本策略（0.0.0/无 tag/无 CHANGELOG）、README 纯中文）。路线图：Phase 0 法律合规硬门（0.5 天：Apache-2.0 + vendor 归属 + 个人痕迹清理）→ Phase 1 治理文件（CONTRIBUTING/CoC/SECURITY/Issue+PR 模板/engines）→ Phase 2 贡献者体验（README 落地页化双语 + 5 分钟体验路径 + 诚实限制文档）→ Phase 3 发布基建（paths-filter CI + CodeQL + tag 驱动 Release + GHCR 镜像）→ Phase 4 社区运营（独立 org 决策 + 发布渠道 + 渐进自动化）。五个待拍板决策：License（推荐 Apache-2.0）、仓库归属（推荐独立 org）、README 语言策略、docs/superpowers 去留（推荐保留作透明开发卖点）、npm 拆包时机（推荐首期只 Docker+源码）。合计 4~6 个工作日达可发布状态
- **来源**: [~/Projects/dagents](~/Projects/dagents), [[opensource-project-practices-from-multica]], [[opensource-project-practices-from-openhuman]], [[opensource-project-practices-from-langflow]], [[opensource-project-practices-from-temporal]], [[opensource-project-practices-from-caveman]], [[opensource-practices-from-lobechat]]
- **关联**: [[agentspace]], [[flowise]], [[ai-workflow-landscape]]

---

## 2026-08-20 · dagents-opensource-plan（执行更新）
- **操作**: 更新执行状态 —— Phase 0~3 全量落地
- **文件**: concepts/dagents-opensource-plan.md
- **内容**: 五个决策按推荐拍板（Apache-2.0 / 独立 org / 英文主 README / 保留 superpowers / 首期不发 npm）后在 `feat/opensource-prep` 分支完成四个提交（43 文件 +1759/−415）：①合规硬门（Apache-2.0 全文 + vendor/agentflow LICENSE/NOTICE 归属 Flowise、/Users/rowan 与 multica-ops 私有技能清理、AGENTS/CLAUDE 去个人化）；②治理文件（CONTRIBUTING 双语、CoC 2.1、SECURITY 含零遥测隐私节与历史审计备注、Issue/PR 模板、9 个 package.json 加 engines node>=22 + 版本 0.1.0、Mil-Agents 旧名清理）；③README 落地页双语（诚实限制节从 workflow-engine.md 提炼）+ devcontainer；④CI/CD（ci.yml 加 dorny/paths-filter 文档跳过 + Node 20→22 修正、CodeQL 限 apps/packages、Dependabot 月度分组、release.yml tag 驱动 amd64/arm64 原生 runner 多架构镜像 + GHCR manifest 合并 + 自动 Release、CHANGELOG 0.1.0、docs/opensource-release-checklist.md 发布手册）。验证：YAML/JSON 全语法通过、README 相对链接全存在、contracts 8 用例 + gateway cli-first 8 用例通过、虚构测试示例 auth.test.ts 修正为真实存在的 cli-first.test.ts。剩余发布日动作（org 创建、<owner> 占位符、v0.1.0 tag、渠道分发）在仓库 docs/opensource-release-checklist.md
- **来源**: [~/Projects/dagents](~/Projects/dagents), 分支 feat/opensource-prep
- **关联**: [[opensource-project-practices-from-multica]], [[opensource-project-practices-from-caveman]], [[opensource-practices-from-lobechat]]

---

## 2026-11-02 · little-talk
- **操作**: 创建 little-talk entity 页，按新确立的「自己探索的项目」管理规范入册（单主页 + raw 子目录 + active 标签；tag 沿用库内既有 active 惯例）
- **文件**: entities/little-talk.md
- **内容**: 网文创作全流程工程化工具集（ZCode Skills + Hooks，~/Projects/little-talk）：AGENTS.md 路由 13 个 story-* Skill（long/short-write、long/short-analyze、long/short-scan、deslop、cover、review、import、setup、story 模糊分发 + browser-cdp）；PreToolUse Hook 守卫「无细纲不写正文」，PostToolUse Hook 检查落盘/截断/占位符/工程词泄漏/复读/标题重复，字数由流程末端 chapter check 单点测量；追踪体系以 _tracking-state.json 为唯一结构化权威，派生 7 栏上下文.md（Compact 恢复入口）/伏笔/角色快照/双时间线/逐章记录。双书验证：《散财成神》至第 1210 章（2026-09-17~10-01 返修/清账/裁定/deslop/修正五类 16+ 份备份的密集质检期，上传_番茄 + 自动发布商业化通路），《朕的2027》至第 600 章。探索目标：Skill 化流水线 vs 手写的产能质量、千章级连续性、流程化去 AI 味
- **来源**: [~/Projects/little-talk](~/Projects/little-talk)
- **关联**: [[agent-world]], [[humanizer-skill]], [[ai-short-drama-workflow]], [[diary-to-book-skill]], [[adapted-6plus1-rss-obsidian-kb]]

---

## 2026-11-11 · openevolve

## 2026-11-20 · linger

- **新增**: `entities/linger.md` — Linger（simplexai-labs）开源本地个人 Agent 深度解析
- **摘要**: Claude 级大脑本地运行：PolyStrata MoE 分层换页使 125B 模型跑 12 GB GPU；LoCoMo 95% 的个人 Wiki 共享记忆（Hindsight）；Another Me 主动助理每晚 "Dreaming" 以规则重写实现自进化；Cua 桌面/浏览器操控 + teamhub（Go）+ node-services（agent/memory/llm-wiki/document/voice）架构
- **来源**: [github.com/simplexai-labs/linger](https://github.com/simplexai-labs/linger), ~/Projects/linger
- **关联**: [[browser-use]], [[superpowers]], [[agentspace]], [[adapted-6plus1-rss-obsidian-kb]]

---

## 2026-11-20 · 全库体检（Linger）
- **操作**: 全库健康检查 + index 修正
- **文件**: index.md
- **内容**: 扫描 199 页（concepts 99 / entities 92 / comparisons 8）。修正 index.md：总页数 170→199，补录 21 个缺失页面（concepts 17 篇：ai-agent-ecosystem、llm-ready-data、loop-engineering、langflow/lobechat/open-design/temporal/kagent 架构与实践系列、ai-design-prompt-templates-yitang 等；entities 4 篇：bitnet、devin-ai、multica-a2a、open-design）
- **待处理**: ①13 页 frontmatter 不全（lobechat/temporal/multica 系列缺 title/created/type 等）；②断链约 30 处（多为指向不存在的 mcp-protocol、skill-system、探真产品设计 等）；③raw/yitang 5 份资料未被任何页面引用（Coco经验萃取Agent、本周学习总结-2026W23、把课程变成AI工具、AI短剧工作流、GEO品牌地基）；④47 页零入链（含 linger、little-talk、openevolve 等新页，部分已入 index）
- **来源**: 本地扫描脚本（Linger 工作区）
- **关联**: [[index]], [[SCHEMA]]

---

## 2026-11-20 · raw/yitang 5 份未引用资料归位（Linger）
- **操作**: 处理全库体检待处理项③——raw/yitang 5 份资料接入 concepts（新建 1 页 + 既有 4 页补链）
- **文件**: concepts/yitang-weekly-review-2026w23.md（新建）；concepts/kecheng-to-ai-tool.md、concepts/experience-extraction-agent.md、concepts/ai-short-drama-workflow.md、concepts/geo-brand-foundation.md（sources 增加 raw 路径、关联补"原文"wikilink、bump updated）；index.md（Concepts 区 +1，总页数 199→200）
- **说明**: 4 份学习笔记（Coco经验萃取Agent、把课程变成AI工具、AI短剧工作流、GEO品牌地基）在 2026-06-07 已各有概念页（同源同日期），不重复建页，改为把 raw 原文挂回 sources 与关联；本周学习总结-2026W23 无对应页，新建周总结页
- **内容**: 新页收敛 2026W23 九篇课程为四个关键词（方法论先行、人在环、显性化、先调研再开枪）+ "用户买的是确定性交付"核心认知，出链 10 个既有页
- **关联**: [[yitang-weekly-review-2026w23]], [[kecheng-to-ai-tool]], [[experience-extraction-agent]], [[ai-short-drama-workflow]], [[geo-brand-foundation]]

---

## 2026-11-20 · 全库修复：frontmatter 补齐 + 断链修复（Linger）
- **操作**: ①补齐 13 页 frontmatter（10 页新增、3 页补字段）②全库断链扫描与修复 ③新建 concepts/mcp-protocol.md
- **文件**: concepts/（lobechat-architecture、temporal-highlights、e2e-practices-from-lobechat、lobechat-highlights、opensource-practices-from-lobechat、agent-world-lobechat-pm-analysis、ai-design-prompt-templates-yitang、oscar-research-methodology、openhuman-highlights、yitang-business-formula、multica-acp-integration、multica-acp-workflow、multica-technical-highlights）+ 新建 concepts/mcp-protocol.md + 断链修复 18 文件（comparisons/truth-verification-competitors、entities/openbb、open-webui、openworker、stripe-hosted-checkout、multica-cli、bitnet、cc-wf-studio、polos、snopes、x-community-notes、devin-ai；concepts/user-pain-points、ai-agent-ecosystem、humanizer-skill、yitang-business-formula、yitang-ai-tools-workflow-ama、yitang-problem-os）
- **内容**: 13 页补齐 title/created/updated/type/tags（created 取 git 首次提交日期，updated=2026-11-20，type=concept）。新建 mcp-protocol（7 处引用，基于通用知识，confidence: medium），index 总页数 199→200。断链处理：改指向已有页 17 处（探真产品设计→tanzhen×5、truthverifier→tanzhen×2、Fiverr/Snopes/Full Fact/NewsGuard/X社区笔记/中国辟谣平台→对应实体页、🏠 Wiki Index→index、Multica→multica、llama.cpp→llama-cpp、ai-agent→ai-agent-ecosystem、ai-coding-agents→ai-agent-ecosystem、claude-code→claude-code-workflow、mcp-server-patterns→mcp-protocol）；改普通文本 12 处（PolitiFact、T-MAC、ollama×2、aisuite、mcp-native、skill-system、prompt-engineering、wechat-ai-writer-pipeline×2、yitang-key-assumption、openbb-api-mcp-setup、durable-execution-for-agents）
- **来源**: 本地扫描脚本 + git log --follow（Linger 工作区）
- **关联**: [[index]], [[SCHEMA]], [[mcp-protocol]]

---

## 2026-12-18 · agentscope

- **新增**: `entities/agentscope.md` — AgentScope 2.0 深度解析（阿里通义实验室 SysML 团队开源的生产级 agent 框架，Apache-2.0）
- **摘要**: 统一 `Agent` 类做 ReAct 状态机（`_next_action` → Exit / Reasoning / Acting），HITL 靠"挂起回复 + 带事件续跑"实现而非阻塞协程；权限 5 种模式 × 4 种行为，判定顺序为 deny 规则 → ask 规则 → 工具自检 → 只读放行 → allow 规则 → 兜底 ASK，BYPASS 明确不保证安全；Python 工具 / MCP / 技能统一进 Toolkit 并按工具组管理；上下文压缩为 5 字段结构化摘要；agent service（FastAPI `create_app`）含 20 组路由、15 张 SQL 表、Redis / SQL 存储、消息总线、APScheduler 单节点定时 + 跨进程唤醒、IM 渠道、RAG、团队管线与 SOP。规模：src 554 文件约 16 万行（app 层 6.9 万），测试 275 文件约 23 万行；PyPI 2.0.13（2026-12-08）
- **来源**: agentscope-ai/agentscope 源码浅克隆（commit 69afb93），https://github.com/agentscope-ai/agentscope ，https://docs.agentscope.io/ ，https://arxiv.org/abs/2508.16279
- **关联**: [[agentscope]], [[agno]], [[adk-python]], [[auto-gen]], [[crew-ai]], [[mcp-protocol]], [[a2a-protocol]], [[temporal]], [[polos]], [[ai-agent-ecosystem]]

---

## 2026-12-18 · rd-agent

- **新增**: `entities/rd-agent.md` — RD-Agent 1.0.0 深度解析（微软亚研 MSRA-MIIC 开源的研发自动化 agent 框架，MIT）
- **摘要**: 把数据驱动研发抽象为"R 提出假设 → D 实现并执行 → 反馈"的循环；`LoopBase` 用元类按方法定义顺序收集 steps，每步成功后把整个 loop 实例落成带 HMAC-SHA256 签名的 pickle 快照，支持恢复、回滚（`withdraw_loop`）和多 loop 并行，但 `feedback` 与 `record` 两步强制串行；通用 `RDLoop` 五步为 direct_exp_gen → coding → running → feedback → record；`Trace` 是实验组成的 DAG 而非线性历史；`CoSTEER` 代码进化器先查知识库再多进程写代码，V2 知识库是"组件—错误"无向图，知识抽取靠 LLM；`CachedRunner` 按任务描述 md5 缓存运行结果。场景：量化（Qlib）、数据科学 / Kaggle / MLE-bench、论文复现、LLM 微调 FT-Dojo（6 领域 19 个 benchmark，LLaMA-Factory + OpenCompass）、Agent² RL-Bench，以及用自家框架修 ruff / mypy 的 CI loop。规模：src 534 文件约 6.6 万行，测试仅 36 文件 0.7 万行（覆盖率门槛 20%）；PyPI 1.0.0（2026-09-23）
- **来源**: microsoft/RD-Agent 源码浅克隆（main@484776c），https://github.com/microsoft/RD-Agent ，https://rdagent.readthedocs.io/ ，https://arxiv.org/abs/2505.14738
- **关联**: [[rd-agent]], [[agentscope]], [[openevolve]], [[lm-evaluation-harness]], [[slime]], [[langchain]], [[prefect]], [[mlflow]], [[ai-agent-ecosystem]]

## 2026-12-30 · rokbot

- **新增**: `entities/rokbot.md` — RokBot 深度解析（自研自托管多 Bot AI 工作空间，AGPL-3.0 + No Claude Rider，v0.3.8）
- **摘要**: 自研 cleanroom 多 Bot AI OS：控制平面 `@rokbot/host`（Node22+TS+SQLite，kernel ~3.5 万行、turn-* 全生命周期拆分 + engine 记忆/压缩/子代理/验证门 + 多级模型路由含 OAuth 与 12 级 fallback）与执行后端 `box`（沙箱 Linux 云电脑，rokbot-box/v1，1337 exec / 1339 GUI / noVNC 6080）彻底分离，从 512MB VPS 到算力池可伸缩且 Bot 可在线混用模式；六端原生客户端（React19/Electron/Compose/SwiftUI）；每 Bot 磁盘 Markdown 记忆双写 SQLite+FTS5；全自研栈（Tailcat Go 隧道、RBDELTA1 差分更新跑 Cloudflare R2、@vmprint 渲染）；混合发布（非 Apple 端 GH Actions、Apple 端本地构建合并同一 Release）
- **来源**: 本地源码 /home/rowan/Projects/rokbot（main@f8b0e624），docs/ARCHITECTURE.md，README.md，box/PROTOCOL.md，https://rokbot.cosfoc.com
- **关联**: [[ai-agent-ecosystem]], [[mcp-protocol]], [[agentscope]], [[agent-sandbox]], [[rd-agent]]
