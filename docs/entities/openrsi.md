---
title: OpenRSI
created: 2026-12-21
updated: 2026-12-21
type: entity
tags: [ai, project, active]
sources: ["FrontisAI/OpenRSI 源码浅克隆（main@6308c33，2026-12-21）", https://github.com/FrontisAI/OpenRSI, https://arxiv.org/abs/2607.28568, https://huggingface.co/FrontisAI]
confidence: high
---

# OpenRSI

> Frontis AI 开源的递归自改进研究计划。核心主张是 Meta-Agent =（Meta-Model + Agent Harness）× Discovery Harness：训练一个会做进化搜索的元模型 Frontis-MA1，配上测试时搜索框架 OpenMLE-Evo、任务与沙箱 OpenMLE-Gym，以及决定"下一步试什么"的发现循环 EDL。论文结果亮眼，但代码、权重、训练数据的许可证都是 CC BY-NC 4.0，只有 EDL 的原创代码例外（MIT），不能直接拿来商用。

---

## 定位

- **是什么**：一个"论文 + 代码 + 权重 + 数据"的合集，不是能一键部署的平台。它回答的问题是：agent 能不能从过去的实验里学会改进 AI 系统本身。
- **给谁用**：做 AI4AI、自动化机器学习工程研究的团队。README 欢迎贡献新任务、环境、评测方法和复现。
- **规模（2026-12-21）**：787 个 Python 文件约 18.2 万行。EDL 约 7.5 万，OpenMLE-ERL 约 5.9 万（含内嵌的 slime），OpenMLE-Evo 约 3.4 万，OpenMLE-Gym 约 1.4 万行。仓库没有 CI。
- **发表**：OpenMLE 和 EDL 在 2026-12-18 公布被 ICLR 2027 接收，EEMA 进了 EMNLP 2026 主会。技术报告是 arXiv:2607.28568（Frontis-MA1），EDL 是 arXiv:2612.26017。
- **注意**：许可证。见"许可"一节。star 数未能核实（GitHub API 限流）。

## 整体架构

```
训练期   OpenMLE-Gym 的 5,758 个任务 ─▶ 用 GLM-4.7 采轨迹 ─▶ SFT ─▶ RL（GSPO，奖励来自沙箱）─▶ Frontis-MA1（30B / 35B）
                                        └─ 代码在 OpenMLE Sandbox 里执行、打分、回传日志 ─┘
测试期 A │ Frontis-MA1 × OpenMLE-Evo（论文主结果走这条）
         │   每步选算子 Draft / Improve / Debug / Crossover ─▶ 生成代码 ─▶ 沙箱 ─▶ 分数入库 ─▶ 选父代再来
测试期 B │ EDL（另一套代码，和 OpenMLE-Evo 没有直接耦合）
             每次试验记证据 ─▶ OEC 策略选下一个算子、来源程序和预算 ─▶ 交给编码 agent 实现 ─▶ 评估 ─▶ 再记证据
```

## 四个组件

| 组件 | 角色 | 要点 |
|---|---|---|
| `OpenMLE-Gym/` | 任务与沙箱 | 把 Kaggle 比赛和数据集做成标准任务包，`openmle-task` 命令行负责构建和评审；沙箱是 Docker Compose 拼的一套服务，提交走 `POST /api/v1/jobs` |
| `OpenMLE-ERL/` | 训练元模型 | SFT 和 RL 两套环境，SFT 内嵌 slime；这一块没有任何测试 |
| `OpenMLE-Evo/` | 测试时搜索 | 跑在内嵌的 Meta `aira-dojo`（AIRA-Evo）上；带 MLE-Bench 和 NatureBench Lite 两个适配器；EEMA 技能在这里 |
| `EDL/` | 发现循环 | OEC 策略加三个示例域；原创代码按 MIT 发布 |

## 一次搜索是怎么走的

1. 任务包进来：`data/public/` 放训练数据和说明，`utils/metric.py` 是评分函数，答案 `test_answer.csv` 不公开。
2. 先 Draft：没有父代，从头写一个完整解。
3. 之后每步在 Improve 和 Crossover 之间按概率选（`crossover_prob` 0.5，前几代不做 Crossover）；无效或不得分的程序走 Debug，调试深度上限 10。
4. 代码提交到沙箱：默认超时 3,600 秒，可用 1 到 8 张 GPU；跑完用 `metric.py` 打分，输出形如 `##SCORE##0.8156`，连同日志返回。
5. 分数进 `ProgramDatabase`（SQLite，每个任务只留前 10 个程序）。选父代看三因子：score 1.0、delta 0.4、novelty 0.25。
6. 预算用完（默认 800 步或 12 小时）后，按 Kaggle 排行榜把最好成绩换算成奖牌，金、银、铜的名额随参赛队伍数变化。

## 训练：Frontis-MA1 怎么来的

- **任务**：5,758 个过了质量门的可执行任务——精选锚点 156、Kaggle 数据集任务 3,362、Kaggle 比赛任务 2,240。构建是一条 LangGraph 图（download、perceive、describe、prepare、metric 等节点），再用 LLM 在五个维度上打 0 到 5 分。
- **SFT 语料**：教师是 GLM-4.7，并行采样加进化轨迹共 26,574 条，去重和 32,768 token 过滤后剩 26,259 条。按算子分：Draft 占 74%，Debug 16.5%，Improve 6.6%，Crossover 2.8%。
- **SFT 超参**：BF16 全参，8×H200，全局 batch 128，学习率 3e-5 余弦衰减，3 个 epoch。
- **RL**：GSPO，学习率 1e-6，16 个 prompt × 16 个样本，回复上限 24,576 token。奖励主体是 `score2reward`（按排行榜上下界做 logistic 映射），另有奖牌、排名和验证集与测试集差距的惩罚。还有 `hack_check`：LLM 裁判判出作弊、或代码没打印验证分数，奖励直接记 -0.5；空代码记 -1（同时另记一份"仁慈"奖励 0）。
- **启动方式**：同步 / 异步 × 单机 / 多机四种脚本。仓库注明验证过的只有 8×H200 上的异步单机。

## EDL：另一种发现循环

- 每次试验记下来源、想做的改动、分数、失败和成本。结果分五类：invalid、new_result、improved、regressed、unchanged，另记一项 `refreshed_best`，表示是否刷新了历史最好。
- README 的例子：试验 1 和 2 都胜过同一个父代，只有试验 1 刷新最好；试验 3 评估失败，留在历史里记为 invalid。
- 内层策略叫 OEC（Operation-aware Evidence Control），一次提交一组"微组合"，控制器先核对来源角色和执行槽位。默认上限 64 个节点、总预算 14,400 秒。
- 三个示例域接的 agent 各不相同。AI4AI-Bench（8 个任务）直接调 Claude Code 可执行文件；MLE-Lite（22 个 MLE-bench 任务）用 LiteLLM 接 Kimi / GLM；nanoGPT 走 Anthropic Messages 接口，搜的是 speedrun 训练器的优化器，目标是八个种子上平均验证损失降到 3.27859 以下所用的最少训练步数；从已发表的 3,290 步基线出发，在 8 张 L20X 上搜 24 小时。
- AI4AI-Bench 上 EDL 八个任务胜七个（两种方法都用 DeepSeek-V4.1-Flash，每题一张 L20X，各四小时探索），唯一输的是 `opd_math_1p5b`：EDL 0.4182，单轮 Claude Code 0.4260。
- 论文还在 NatureBench Lite 的 10 个任务上评了 EDL，但对应的启动器没有随这次发布放出。

## 结果（作者自报）

| 对比 | 设置 | 结果 |
|---|---|---|
| 模型增益 | 同一 OpenMLE-Evo；MLE-Bench Lite 22 题，3 次独立运行，每题 12 小时、一块 RTX 4090 限 12 GB 显存 | Qwen3.6-35B-A3B 39.39% → Frontis-MA1-35B 60.61%；30B 一档 34.85% → 53.03% |
| 换搜索系统 | 同一个 35B 权重 | OpenMLE-Evo-Max 71.21% |
| 固定模型换 harness | GLM-5.2 | Claude Code 59.09%，OpenMLE-Evo 62.12%，Evo-Max 66.67% |
| 迁移 | NatureBench Lite 10 题，4 小时预算 | 追平或超过已发表结果：7/10，基座 5/10 |
| EEMA 技能 | GPT-5.4-medium，同样 12 小时 | 获奖任务 11 → 17（共 22 题）；只加失败预防技能，执行成功率 81.4% → 88.9% |
| 搜索效率 | 对原版 AIRA-Evo，66 组匹配运行 | 模型 token 少 41.7%；每百万 token 的"刷新最好"次数 1.77 → 3.27 |

文档自己划了三条边界：(1) 这些是"模型 + harness"的联合结果，Evo-Max 的数字不得当作纯模型增益；(2) `OpenMLE-Evo/docs/validation.md` 写明仓库里的两项验证（静态检查、GPU 冒烟）都不能独立复现论文表格；(3) NatureBench Lite 只有 10 题，是迁移证据，不是对 90 题全集的断言。

## 许可

- 仓库根 `LICENSE` 是 CC BY-NC 4.0，覆盖 OpenMLE-Gym、OpenMLE-ERL、OpenMLE-Evo 的原创代码和文档：署名后可共享、改编，不得商用。
- Hugging Face 上 Frontis-MA1-30B / 35B 的模型卡和 `OpenMLE-SFT-Traces` 数据集标的也是 `cc-by-nc-4.0`；`OpenMLE-Tasks` 标的是 `other`。
- `EDL/LICENSE` 是 MIT，但 EDL 的 README 接着说明：AIRA / Dojo 和 Agentic-Brain 的适配材料是 CC BY-NC 4.0。核心决策策略 OEC 的规划器模块正是改编自 Agentic-Brain。
- 第三方各随各的：slime 是 Apache-2.0，aira-dojo 是 CC BY-NC 4.0，modded-nanogpt 是 MIT，Qwen 基座是 Apache-2.0。
- 任务数据放得不全：5,758 个任务只有 1,415 个给了完整包，其余 4,343 个因源数据的许可和版权限制只给了重建脚本。

## 项目结构

```
OpenRSI/
├── OpenMLE-Gym/     # 任务构建（builder_core、metadata_pipeline）、评审（openmle_gym）、沙箱（openmle-sandbox）
├── OpenMLE-ERL/
│   ├── SFT/         # 轨迹采集与筛选脚本、内嵌的 slime/、tts_search 运行时
│   └── RL/          # generate_mle.py、reward_func_utils.py、program_database.py、四种启动脚本
├── OpenMLE-Evo/     # tts_search/（配置、提示词、技能注入）、skills/（EEMA）、benchmarks/、third_party/aira-evo
├── EDL/             # ai4ai-bench/（rsi/oec、search.py）、discovery/、nanogpt/、examples/
├── docs/            # release.md、training.md、results.md
└── LICENSE  NOTICE  # 根许可证与第三方声明
```

## 技术栈

| 类别 | 技术 |
|---|---|
| 语言 | Python ≥3.10（Gym）、≥3.11 且 <3.13（Evo）；uv 管环境 |
| 训练 | slime（SFT 内嵌一份，RL 钉在上游某个提交）、GSPO、SGLang；8×H200 |
| 搜索 | Meta `aira-dojo`（内嵌）、Hydra 配置、LiteLLM、SQLite |
| 任务构建 | LangGraph 加 LangChain、Kaggle API |
| 沙箱 | Docker Compose：Nginx、FastAPI、PostgreSQL、Redis；常驻的 AIO Sandbox 容器；NFS 加本地 NVMe |
| 评测 | MLE-Bench Lite（22 题）、NatureBench Lite、AI4AI-Bench |
| 测试 | Gym 11 个测试文件，Evo 11 个（74 个用例），EDL 89 个（另有 17 个第三方文件）；ERL 没有；全仓库无 CI |

## 构建与使用

```bash
# EDL 的 CPU 示例（需 Python 3.11+，只用标准库）：不需要 GPU、权重或 API key
git clone https://github.com/FrontisAI/OpenRSI.git && cd OpenRSI/EDL
PYTHONPATH=ai4ai-bench python3 examples/inspect_trials.py

# OpenMLE-Gym：构建任务、评审任务
uv pip install -e "OpenMLE-Gym[build,evaluator,input]"
openmle-task build --help       # 从 Kaggle 比赛 slug 构建任务包
openmle-task evaluate --help    # 结构检查 + 指标冒烟 + LLM 质量评审

# OpenMLE-Evo：在一个 NatureBench 任务上跑通搜索（--smoke 只生成并评估一个候选）
cd OpenMLE-Evo && pip install -r requirements.txt   # 即 -e . 和 -e ./third_party/aira-evo
```

- 安全边界：OpenMLE-Gym 的 `--execution-mode isolated` 用 Docker 或 Podman 跑生成的代码——断网、只读文件系统、去掉全部 capability、非 root，运行时或镜像缺失时任务直接失败，不退回进程内执行。OpenMLE-Evo 的本地示例提醒，Conda 只隔离 Python 依赖，代码以你自己的用户权限运行。
- 多控制器部署时，前面加一个 Router（端口 6591）按空闲 GPU 优先转发；单控制器直连 6580。控制器接口的 `verify_api_key` 只认写死在源码里的一个 key（`api_server.py:379`），对外部署前必须改掉。

## 设计权衡

1. **把搜索算子当成模型的"母语"**：训练教的四个操作就是测试时用的四个操作，SFT 和 RL 都围绕它们。模型和 harness 配合紧密；代价是模型绑定这套 harness，`results.md` 没有给出 Frontis-MA1 在 Claude Code 这类通用 harness 上的成绩。
2. **奖励全部落在真实执行上**：分数来自沙箱里跑 `metric.py`，RL 还加了作弊检查和验证 / 测试差距惩罚。代价是必须有沙箱集群，每道题 12 小时 GPU 时间。
3. **任务靠自动构建加 LLM 评审**：5,758 个任务里 97% 来自 Kaggle 自动转换。规模大，但数据许可不能跟着放，四分之三的任务只给了重建脚本。
4. **搜索循环建在别人的运行时上**：OpenMLE-Evo 的搜索跑在内嵌的 aira-dojo 上，自己写的是适配器和配置。省力，但 aira-dojo 的 CC BY-NC 许可也带了进来。
5. **结果口径诚实**：文档明确区分模型增益和系统增益，承认验证不能复现论文表格，NatureBench 只报 10 题。
6. **工程成熟度参差**：ERL 没有测试，全仓库没有 CI；沙箱的 worker 是静态清单，不能自注册；README 里的 OpenMLE-Evo-Max 没有随仓库发布的配置。
7. **EDL 和 OpenMLE-Evo 是两套代码**：顶层公式把它们写成一个 Meta-Agent 的两部分，但代码里没有直接耦合，EDL 自己的编码 agent 是 Claude Code 或 Kimi / GLM，不是 Frontis-MA1。

## 版本与路线

- 2026-06 发布 NatureBench 和综述 "Self-Improving Agents in the Era of Experience"；2026-07-31 发布 Frontis-MA1 权重、OpenMLE 代码栈和数据集；2026-08 开源沙箱，EEMA 被 EMNLP 接收。
- 2026-12-09 EDL 并入；2026-12-14 发布 RSI-Rewardbench，576 对实验、31 个基准，测模型能否在运行前预判哪个实验更好，最好的模型 66.3%，随机是 44.1%；2026-12-18 OpenMLE 和 EDL 被 ICLR 2027 接收。

## 生态与关联

- 与 [[slime]]：OpenMLE-ERL 的 SFT 内嵌了一份 slime，RL 钉在上游某个提交。
- 与 [[reef]]：都从执行反馈里学。Reef 是通用的学习闭环基础设施，训练后端同样有 slime；OpenRSI 是一个押注在"进化搜索"上的具体元模型。Reef 的 OPD 是在线蒸馏，这里的 SFT 语料离线采自 GLM-4.7。
- 与 [[openevolve]]：Draft / Improve / Debug / Crossover 加程序库，就是把进化式程序搜索用到机器学习工程上。OpenEvolve 进化单个程序，这里进化的是"提交给 Kaggle 任务的解"。
- 与 [[rd-agent]]：都上了 MLE-Bench，但口径不同。RD-Agent 报的是全量 30.22%，OpenRSI 用的是 Lite 的 22 题，不能直接比。
- 与 [[skill-self-evolution]]：EEMA 把反复出现的错误沉淀成技能文件（23 个任务技能、12 本 playbook），和 vault 里这篇讲的是同一类方法。
- 与 [[claude-code-workflow]]：EDL 在 AI4AI-Bench 上直接拿 Claude Code 当编码 agent，并把它作为对照基线。
- 生态全景见 [[ai-agent-ecosystem]]。

## 相关链接

- GitHub：https://github.com/FrontisAI/OpenRSI
- 网站：https://frontisai.github.io/OpenRSI/
- 论文：arXiv:2607.28568（Frontis-MA1）、arXiv:2612.26017（EDL）、arXiv:2606.24530（NatureBench）、EEMA 见 ACL Anthology 2026.emnlp-main.873
- 权重与数据：https://huggingface.co/FrontisAI
