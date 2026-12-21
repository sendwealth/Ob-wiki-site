---
title: Reef
created: 2026-12-21
updated: 2026-12-21
type: entity
tags: [ai, project, active, platform]
sources: ["Human-Agent-Society/reef 源码浅克隆（main@6e7e7bc，2026-12-20）", https://github.com/Human-Agent-Society/reef, https://reefinfra.ai/docs/, https://pypi.org/project/reef-infra/]
confidence: high
---

# Reef

> Human-Agent-Society 开源的"持续自改进 agent 基础设施"（Apache-2.0，Python ≥3.12，PyPI 包名 `reef-infra`）。核心命题是"一个 AI agent = harness + 模型"，Reef 两者都管：站在模型前面记录每次调用，收下对这次调用的反馈，据此训练新权重或进化出新 harness，再决定新版本是否上线，而 agent 全程不停。

---

## 定位

- **是什么**：一个部署就是 `reef serve -c serve.yaml` 起的一组服务，夹在 harness 与模型之间，对外提供 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 三套模型接口。任何 OpenAI 兼容客户端把 base URL 指过来就能用。
- **给谁用**：想让 agent 从自己的使用数据里变好的人。权重路线要 GPU（Slime + SGLang）或 Tinker；harness 路线只要一个模型 API。
- **规模（2026-12-21）**：`reef/` 800 个 Python 文件约 18.1 万行；测试 674 个文件约 21.1 万行，比源码还多。源码里 `train` 3.4 万、`control` 3.3 万、`storage` 1.9 万、`core` 1.5 万、`inference` 1.4 万、`harness` 1.3 万行。
- **版本与状态**：PyPI 上版本号最高的是 0.2.0（2026-10-14，同日还上传了 0.1.3），README 说明它落后于文档且不含 recipe。README 的 2026-11 公告写明正在重构为"控制面 + worker"架构，部分 recipe 在 main 上可能跑不通。star 数未能核实（GitHub API 限流）。

## 整体架构

```
harness / 客户端 ─(Chat Completions · Responses · Anthropic Messages)─▶ inference ─▶ SGLang · vLLM · 远端引擎 · 上游 provider
     │  ◀─ x-reef-agent-record-id（回执）+ x-reef-artifact-id（应答版本）     每次调用落一条 record
     │
     └─ POST /reef/report {score, references: [回执]} ─▶ control：校验、提交、决定下一步工作
                                                          ▲
       ┌───────── work queue（共享存储；服务间唯一通道）──────┼─────────┐
       ▼                        ▼                        ▼         │
    samples                 training                evaluation      │
report→轨迹→样本→job   slime·tinker·spindle·harness   Harbor trial 在沙箱里跑 │
                       四个训练后端             候选版本，按阈值判定      │
       └───────────┬────────────────────┬──────────────┘         │
                   ▼                    ▼                        │
 artifact（不可变版本；git-LFS 仓库或 Hugging Face）   commit（带编号的历史）
                   └─ activation rule（always / never / evaluated）─▶ 更新 served，inference 换权重
```

- 四层依赖：Entry（`config`、`deploy`、`data`、`assembly`、`plugins`、`testing`）→ Control（`control`）→ Domain（`samples`、`train`、`evaluation`、`inference`、`routing`、`harness`）→ Foundation（`core`、`protocol`、`storage`、`artifact`、`execution`、`observability`、`integration`）。只能向下依赖，`tests/contributing/test_codebase_structure.py` 对照 `reef/README.md` 强制校验。
- 七个服务：control、inference、samples、training、evaluation、data、harness，共享一份状态。单机上 `reef serve` 把七个服务跑在一个进程里，`--service NAME` 可以拆开。

## 一次完整循环

1. **调用**：`POST /v1/chat/completions`，头 `x-reef-scenario` 指定场景，`model: active` 表示当前在线版本（写某个版本的 ID 则定点调用）。鉴权是 `Authorization: Bearer $REEF_TOKEN`（或 `x-api-key`）。
2. **记录**：inference 应答并落一条 record，响应头带回执 `x-reef-agent-record-id` 和应答版本 `x-reef-artifact-id`。
3. **上报**：一次 run 结束后 `POST /reef/report`，带 `score`、`references`（回执列表）、`feedback`、`metadata`。report 必须含什么由 recipe 决定，类型不对返回 400。
4. **排队**：control 在场景锁下校验并追加记录；后台的 `StoreChangesWatcher` 每 1 秒看一次记录序号和队列，唤醒后续工作。
5. **采样**：samples 服务把 report 引用的回执展开成完整轨迹，按 recipe 的 `min_score` 筛选，攒够 `job-samples` 份成一个 job。
6. **训练**：training 服务只认领 `jobs` 队列里 `training_job:<组件名>` 的工作项，交给后端算法；每个 checkpoint 提交为一个 artifact。训练本身从不激活版本。
7. **评估与激活**：`always` 立即上线；`evaluated` 要等评测均分达到 `min_mean_score`；`never` 由人指定。control 写一条 commit 并更新 `served`。
8. **换版本**：inference 给引擎换权重（vLLM 走 `update_weights_from_disk`；SGLang 走 `sglang.srt.plugins` 入口点装的插件），下一次请求由新版本应答。

## 核心概念

| 概念 | 含义 |
|---|---|
| Deployment | 一个运行中的 Reef：`serve.yaml` 说在哪服务模型、用哪个后端训练、数据放哪；启动时读一次，改了要重启 |
| Scenario | 一个工作负载（一个 agent 或一个产品功能），有自己的记录、训练和版本；请求用 `x-reef-scenario` 指定 |
| Recipe | 一个 scenario 怎么学：用哪些反馈、怎么变成训练数据、多少份算一个 job、新版本何时上线。运行中用 `reef scenario mount` 挂载，不挂就只记录 |
| Algorithm | 训练后端自带的算法，recipe 只按名字引用：权重用 `job-parameters.objective`，harness 用 `evolution.method` |
| Record 与回执 | 每次模型调用或每次 report 存为一条 record；`x-reef-agent-record-id` 是它的 ID，report 靠它关联到具体调用 |
| Artifact | 不可变的版本，用 `artifact_id` 标识；Reef 保留每一个，包括没上线的 |
| Commit | scenario 历史里带编号的条目（训练步、激活、导入、恢复……），`activated` 标明那次训练产出的版本是否在线 |
| Component | 被训练和版本化的部分：`weights` 或 `harness`，各有自己的版本选择 |

任务分三类：开放式发现（同一难题反复尝试、目标可度量、没有已知答案）、有标准答案的离线任务、从使用中在线学习。

## 四个训练后端与算法

| `training.backend` | 需要 | 产出 | 内置算法 |
|---|---|---|---|
| `slime` | Ray 集群上的 Slime + Megatron + SGLang rollout 引擎 | 全量权重，或设了 LoRA rank 时的 adapter | `sft`、`slime_dataset`、`sao`、`sdft`、`opd`、`opsd`、`sdpo`、`tttd`、`openclawrl` |
| `tinker` | Thinking Machines 的 Tinker API key | 远端训练的 LoRA，服务时用 tinker-cookbook 转成 PEFT adapter | `sft`、`tttd` |
| `spindle_full` | Tinker 兼容的 Spindle 服务 | 全参数权重（复用 Tinker 的 job loop） | 同上 |
| `harness` | 只要一个模型 API | harness 文本树的新版本 | `gepa`、`meta_harness`、`ace`、`reasoning_bank`、`reefine`（beta） |

- `recipes/` 是食谱目录：`minimal`（sft 模板）、`tttd`、`openclawrl`、`sao`、`sdft`、`sdpo`、`opd`、`gepa`、`meta_harness`、`ace`、`reasoning_bank`，beta 区还有 `coral`、`reefine` 和三个任务生成器（`autoenvscaling`、`continual_envs`、`spade`）。recipe 不进 wheel。
- 算法要点：蒸馏一族（`sdft`、`opd`、`sdpo`，外加 `opsd`）都是 `DistillAlgorithm` 的薄子类；SAO 同时训练 actor 和 critic 两个模型，用价值模型取代对比组，一个 prompt 一条 rollout 就够；TTT-Discover 给每条 rollout 算自适应熵优势。
- 生成的任务要过两道 Harbor 实跑：参考解必须得 1 分、什么都不做的 nop agent 必须低于 1 分——"可解，且不白给"。

## Harness 进化

- harness 就是一棵文本文件树（`HarnessTree`：路径 → UTF-8 文本）。适配器的 `adapter.yaml` 说明文件放在哪、agent 怎么跑。内置 8 个适配器：Claude Code、Codex CLI、opencode、pi、DeepSeek Harness、Hermes Agent、Reef 自带的 `reef-native`，以及把"一个 Python 程序"当 harness 的 `python`。
- 树里不许有密钥：`tree/checks.py` 的 `reject_inline_secret` 等检查在发布前拒绝内联凭据和"指令覆盖"形状的文本；模型绑定在渲染时才注入。
- `GET /reef/harness?form=rendered|source|client` 下发当前树，响应头 `x-reef-artifact-id` 标明版本；`reef-native serve` 默认每 60 秒轮询，新版本在一轮对话的两个步骤之间替换，渲染失败就沿用旧版本。
- agent 的模型调用经本地 capture 代理（转发 `/v1/chat/completions`、`/v1/responses`、`/v1/messages`），agent 拿不到 provider key。
- 评测在 Harbor 任务上跑：Harbor 起任务容器，装 agent、拷入渲染后的树、跑任务、verifier 打分，reward 和回执再 report 回 Reef。
- README 提醒把下发的树写在 agent 项目目录之外：会话会写自己的项目目录，树放在里面可能改变下一次会话运行的内容。

## 存储、部署与运维

- **SQL**：默认 SQLite（开 WAL），PostgreSQL 走 `postgres` extra（psycopg 3），由 `storage.record_backend` 选择。表结构是手写的 `SchemaStep`，按版本表逐级升级，没有 Alembic。多机共享时用 PostgreSQL（schema `reef_records`、`reef_records_coordination`、`reef_data`）。
- **work queue**：租约默认 60 秒，`LeaseExtender` 在后台每三分之一租期续一次；默认 3 次尝试，租约过期的项由 `requeue_expired` 收回。同一 `(queue, item_id)` 幂等，payload 不同抛 `WorkConflictError`。PostgreSQL 下用 `FOR UPDATE SKIP LOCKED` 抢占。结束的工作项保留 7 天。另有 `control_lease`（默认 30 秒）选出唯一活跃的 control，失去租约的进程自行 SIGTERM，转成 standby。
- **版本仓库**：artifact 存在 git-LFS 仓库里，也可以放 Hugging Face（移动引用放 `refs/heads/reef/`，固定引用放 `refs/tags/reef/`）。
- **流量与回滚**：`POST /reef/scenarios/{s}/update` 的 `served: {artifact_id: weight}` 按权重拆流量（0–100，和为 100）；`POST .../restore {"commit_number": n}` 回滚。
- **沙箱**：Linux 用 bubblewrap，macOS 用 Seatbelt，云端 E2B（单次上限 3600 秒）和 Modal。评测 rollout、任务 oracle 检查、agent 代码都在沙箱里跑。
- **可观测**：trace 走 OpenTelemetry OTLP/HTTP，训练指标走 W&B，都是可选 extra。自带 UI 只有两个自包含的 HTML 页面，没有总览面板。
- **路由**：可选接入 vllm-project 的 Semantic Router，按 scenario 规则在多个目标间路由（`model: auto` 走默认目标，命中关键词或领域规则则转给另一个目标）。
- **扩展点**：`reef/plugins/` 列了 12 种可替换接口（训练后端、推理运行时、激活规则、artifact 后端、沙箱、数据存储等）。外部代码只能从 `reef.protocol`、`reef.plugins.<kind>`、`reef.assembly`、`reef.testing` 四处导入，`protocol` 只依赖标准库。

## 项目结构

```
reef/
├── cli.py            # `reef` 命令，只有 serve 和 scenario 两个子命令
├── config/ deploy/   # 配置读取；reef serve 的进程编排、就绪检查、看门狗、反向关停
├── control/          # 场景加载、report 校验、训练器、后台 worker、HTTP 路由（api/）
├── samples/          # report → 轨迹 → 样本；generated_tasks/ 与 generator/ 负责生成任务
├── train/            # slime_backend/ tinker_backend/ spindle_backend/ harness_backend/，jobs/ 与 service/
├── evaluation/       # 候选版本打分与激活规则；service/ 在沙箱里跑 rollout
├── inference/ routing/   # 对外的模型路由、SGLang / vLLM 引擎、远端引擎；Semantic Router 接入
├── harness/          # adapters/（8 个）、tree/、runs/、harbor/、runners/（reef-native）
├── core/ protocol/ storage/ artifact/ execution/ observability/ data/   # 共享类型与 work 契约、SQL 存储、版本仓库、进程与沙箱、数据服务
└── plugins/ assembly/ testing/   # 扩展点目录、嵌入用的装配 API、给外部代码的测试工具
recipes/ tutorials/ tests/ docs/ docker/   # 食谱与示例；只有 docker/Dockerfile.reef 一个镜像
```

## 技术栈

| 类别 | 技术 |
|---|---|
| 运行时 | Python ≥3.12（CI 只测 3.12）；setuptools + setuptools-scm；分发名 `reef-infra` |
| Web | aiohttp；OpenAI / Responses / Anthropic Messages 协议（路由定义在外部包 `reef-client`，一个零依赖的协议客户端） |
| 存储 | SQLAlchemy 2 + SQLite（默认）或 PostgreSQL（psycopg 3）；git + git-LFS；可选 Hugging Face Hub、S3 |
| 推理 | SGLang（可装 `sglang.srt.plugins` 插件）、vLLM、Ray |
| 训练 | Slime（钉在 git 提交，GPU 镜像基于 `slimerl/slime`）、Tinker SDK 0.43 + tinker-cookbook 0.8、PEFT |
| 评测与沙箱 | Harbor 0.25–0.27、reef-eval、bubblewrap / Seatbelt / E2B / Modal |
| 可观测 | OpenTelemetry、W&B（均为可选 extra） |
| 工具 | uv、ruff、black、isort、autoflake、mypy、pytest + xdist（`--dist worksteal`）、pre-commit |

## 构建与测试

```bash
# 安装（开发）
git lfs install && git submodule update --init --recursive
uv venv --python 3.12 && source .venv/bin/activate
uv pip install -e ".[dev]" -e ./third_party/reef-client && pre-commit install
uv pip install -e ".[slime]" && uv pip install --no-deps --group runtime   # 仅权重训练需要
# 检查（CI 顺序：pre-commit → 设计策略脚本 → mypy）
pre-commit run --all-files && python -m mypy
# 测试：整套需要训练依赖才能收集；覆盖率门槛 80%
python -m pytest tests/ -n 8 --cov=reef --cov-report=term
# 最小闭环（只记录不训练，不需要 GPU）：先 export REEF_TOKEN 与 REEF_UPSTREAM_API_KEY，再起服务、建场景、调用、拿回执、上报
reef serve --provider openai
curl http://127.0.0.1:8900/reef/scenarios -H "Authorization: Bearer $REEF_TOKEN" -H "content-type: application/json" -d '{"name": "hello", "model": "gpt-4o-mini"}'
curl -sS -i http://127.0.0.1:8900/v1/chat/completions -H "Authorization: Bearer $REEF_TOKEN" -H "x-reef-scenario: hello" \
  -H "content-type: application/json" -d '{"model": "active", "messages": [{"role": "user", "content": "Hi"}]}'   # 记下 x-reef-agent-record-id
curl http://127.0.0.1:8900/reef/report -H "Authorization: Bearer $REEF_TOKEN" -H "x-reef-scenario: hello" \
  -H "content-type: application/json" -d '{"score": 1.0, "references": ["<回执>"]}'
```

CI 还跑了几个自研脚本：`check_python_design.py`（设计策略）、`check_python_statements.py`（源码里禁用 `assert` 和 `del`）、`check_codebase_structure.py`（分层图）、`check_plugin_reference.py`（插件目录）。文档页由脚本生成，和代码不一致就失败。

## 设计权衡

1. **先记录、后学习**：不挂 recipe 的场景只记录不训练，学习靠 mount recipe 显式开启，默认路径没有训练开销。
2. **recipe 与 algorithm 分家**：控制面决定"反馈变成什么、何时开 job、何时上线"，算法是训练后端的内置件。代价是 recipe 不进 wheel，PyPI 包不含 recipe 和示例。
3. **服务间只走 work queue**：`AGENTS.md` 明文规定，payload、result、progress 都必须是 `Message`，禁止手读存储键。好处是任何服务都能用 `--service` 拆成独立进程，代价是每个交互都要先定契约。
4. **不可变 artifact + 带编号 commit**：回滚、流量拆分、评测都引用 `artifact_id` 或 commit 号，语义简单。代价是存储只增不减，靠 20 GiB 的记录保留上限兜底（只删最旧的推理记录，评测调用不删）。
5. **训练不激活**：`JobLoop` 的注释写明 "Training never activates an artifact"。上线与否只由 activation rule 决定，评测因此可以独立替换。
6. **harness 是纯文本树且禁止密钥**：可 diff、可版本化、可直接下发。代价是模型绑定必须渲染时注入，每个 agent 都要写适配器。
7. **分层靠测试强制**：四层依赖、外部导入白名单、包结构图都由 `tests/contributing/` 对照代码检查。工程约束很重，改动成本高。
8. **基座在 CPU 上就能装**：核心依赖不含训练和 GPU 包，Slime、SGLang 都放在 extra 和 dependency group 里。代价是完整功能要 GPU 镜像。
9. **结果如实标注局限**：多为单次运行，自己写明不估计种子方差；Meta-Harness 没超过上游、ReasoningBank 无测量结果，都照实写。

## 版本与成果

- 2026-08 开源（`reef-client` 首个版本 2026-08-17）；2026-09 `reef-infra` 0.1.0 上 PyPI，带来 GEPA / SDFT / SDPO / Meta-Harness 和 Responses API；2026-10 加入 Tinker 训练组件、Modal 沙箱、Hugging Face 版本仓库和 OPD，发 0.2.0；2026-11 加入流量拆分、Semantic Router 和 `python` 适配器，并开始重构。
- 以下是各 recipe 结果页的数字，均为作者自报、基本是单次运行，未经独立复现：
  - OPD（AIME'24，Qwen3-8B，55 次更新，8×H100）：41.0% → 52.1%，教师模型 80.2%。
  - SDPO（SciKnowEval 化学，Qwen3-8B，100 步）：41.2% → 71.7%，第 75 步峰值 74.4%。
  - SAO（Qwen3-30B-A3B-Thinking，无工具）：比未训练模型在 AIME 和 IMO 上高 2–4 分，HMMT 持平；同期 GRPO(+DIS) 到 140 步跌到 10% 以下。
  - SDFT（Qwen2.5-7B 两阶段技能流）：学完第二项技能后第一项保持 61%，SFT 对照掉到 56%。
  - TTT-Discover（Qwen3-8B，2×B200）：Erdős 最小重叠问题 25 步认证值 0.38094（目标 0.38080），Packing 26 问题 50 步 2.635983（目标 2.636）。
  - GEPA（AIME，2 个种子）：比上游 GEPA 平均多 3.33 pp，但一个种子 +8.67、另一个 −2.00，README 自己写明差异会变号。
  - Meta-Harness（Terminal-Bench 60 题）：基线 20/60，选中 23/60，上游实现 24/60。ACE 只有一次历史运行，README 明言"不是改进或论文复现声明"；ReasoningBank 写"无测量结果"。

## 生态与关联

- 与 [[slime]]：Slime 是 Reef 默认的权重训练后端，每个 job 在 Ray 集群上起一个 driver 进程；仓库的 GPU 镜像直接基于 `slimerl/slime`。
- 与 [[agentscope]]：AgentScope 是通用 agent 运行时，管一个 agent 怎么跑；Reef 不管 agent 怎么跑（自带的 `reef-native` 只是示例），管的是 agent 外面的学习闭环。理论上把 AgentScope 应用的模型调用指向 Reef 的 `/v1`，就能被记录和上报。
- 与 [[rd-agent]]：都是"跑候选 → 评估 → 留下更好的"。RD-Agent 的对象是实验和代码，历史是 DAG；Reef 的对象是权重版本和 harness 版本，历史是不可变 artifact 加带编号的 commit，还带在线服务和流量切换。
- 与 [[openevolve]]：GEPA、Meta-Harness 和 OpenEvolve 同属"LLM 改写候选 → 评估 → 选优"的进化式优化；Reef 的 `python` 适配器更是直接把一个 Python 程序当作可进化的 harness。生态全景见 [[ai-agent-ecosystem]]。
- 与 [[deepseek-harness]]：Reef 内置 `dsh` 适配器，把 DeepSeek Harness 当作可进化的 harness（npm 包 `@deepseek-ai/dsh`）。
- 与 [[langfuse]]、[[mlflow]]：Reef 自己的可观测很薄，trace 交给 OpenTelemetry 后端，指标交给 W&B，没有自建的追踪和实验管理界面。
- 与 [[agent-sandbox]]：Reef 的沙箱是单机 bubblewrap / Seatbelt 加云端 E2B / Modal，没有 Kubernetes 这一层。
- 评测依赖 Harbor 的 agent 任务格式，与 [[lm-evaluation-harness]] 同类但面向 agentic 任务。

## 相关链接

- GitHub：https://github.com/Human-Agent-Society/reef
- 文档：https://reefinfra.ai/docs/ （先读 How Reef works）
- PyPI：https://pypi.org/project/reef-infra/
- 方法论文：GEPA arXiv:2507.19457、ACE arXiv:2510.04618、ReasoningBank arXiv:2509.25140、Meta-Harness arXiv:2603.28052（出处是仓库 `train/harness_backend/methods/__init__.py`）
