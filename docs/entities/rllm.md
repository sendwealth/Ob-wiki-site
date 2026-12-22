---
title: rLLM
created: 2026-12-22
updated: 2026-12-22
type: entity
tags: [ai, project, active]
sources: ["rllm-org/rllm 源码浅克隆（main@61cbf29，2026-12-17）", https://github.com/rllm-org/rllm, https://docs.rllm-project.com/, https://rllm-project.com/]
confidence: high
---

# rLLM

> 伯克利 Sky Computing Lab 开源的 agentic RL 训练与评测框架（Apache-2.0，全称 Reinforcement Learning for Language Agents），口号是"任意 harness、任意后端、任意基准"。做法是把 Claude Code、Codex 这类现成的编码 agent 原样跑进沙箱，agent 照常调用 OpenAI 兼容接口，一个模型网关在不改 agent 代码的前提下记下每次调用的 token id 和 logprob，评完分再用 GRPO 等算法更新权重，同一份 agent 代码评测和训练通用。最值得学的是任务模型（Harbor 兼容的两种磁盘形态加一个统一的 Runner）和"轨迹靠网关重建"；要警惕的是默认值面向可信环境：所有 CLI harness 都以自动确认的模式启动，沙箱不断网，网关没有鉴权，用远程沙箱时还会自动开公网隧道。

---

## 定位

- **是什么**：训练语言 agent 的 RL 框架。它要解决的问题是"agent 是别人写好的黑盒，怎么拿到训练需要的 token 级数据"，答案是让 agent 的 `base_url` 指向一个网关，由网关记录。README 用 DeepScaleR、DeepCoder、DeepSWE、FinQA 四个模型的结果给它背书，这些数字未经独立复现。
- **给谁用**：想在自己的 agent 和数据上做 RL 的研究团队。它不是平台：没有多用户和服务化，运行状态都放在 `~/.rllm/` 下。
- **规模**：`rllm/` 289 个 Python 文件 62,159 行，整个仓库 521 个文件 97,234 行。`tests/` 95 个文件，其中 87 个 `test_*.py`。模型网关是仓库里的独立包 `rllm-model-gateway`，自带 22 个测试文件。
- **状态**：`pyproject` 版本 0.3.0.pre，最新提交 2026-12-17。远端有 4 个 tag（v0.2.0、v0.2.1、v0.2.1.post1、v0.3.0-pre），近期的迭代没有打 tag。没有发布到 PyPI，只能从 git 安装。约 6k star、656 fork，取自 shields.io 徽章的约数。

## 整体架构

```
            rllm eval <基准> · rllm train <基准> · Python API
                               │
 Task ──▶ Runner ──▶ AgentFlow（harness 或 @rllm.rollout）──▶ Episode ──▶ Evaluator ──▶ EvalOutput
            │ 起沙箱       │ OpenAI 兼容请求，base_url 指向网关          │ reward 写回每条 Trajectory
            ▼              ▼                                            ▼
     模型网关 rllm-model-gateway                        Transform：按 {task_id}:{name} 分组
     · 按会话路由，注入 logprobs、return_token_ids，每次调用落 SQLite   → 优势估计 → 策略更新（verl / tinker / fireworks）
     · 转发给 vLLM 等推理 worker                          └─ weight_version 写回网关 ─▶ 下一批 rollout
 沙箱 docker · local · modal · daytona
```

## 一次训练循环

1. 引擎为每个 Episode 在网关上开一个会话，把 `AgentConfig.base_url` 设成 `<网关>/sessions/<episode uid>/v1`（`rllm/engine/agentflow_engine.py`）。agent 代码和评测时完全一样。
2. 网关的中间件往请求里注入 `logprobs` 和 vLLM 的 `return_token_ids`，转发给 worker；返回后把 prompt 和 completion 的 token id、每个 token 的 logprob、完整对话记成一条 `TraceRecord`。
3. `evaluator(task, episode)` 给出 `EvalOutput`（reward、is_correct、signals），reward 写回 Episode 里的每条 Trajectory。
4. 富化：按时间顺序把网关的 trace 逐个贴回 Step，补上 `prompt_ids`、`response_ids`、`logprobs`。训练路径上是严格的，token id 缺失就报 `EnrichMismatchError`，让引擎重发这次 rollout。
5. 转换：按 `{task_id}:{trajectory.name}` 把 Trajectory 分成组；多轮对话里只要后一步的 prompt 是前一步的延长，就合并成一行，`response_mask` 只在模型输出的 token 上为 1，工具观察和系统消息为 0（`rllm/trainer/verl/transform.py`）。不延续的 step 另起一行。
6. 过滤（拒绝采样、压缩过滤），转成后端格式，算 logprob，估优势，更新策略。超时或超过轮数上限的 step 不进损失。更新后把权重版本号写回网关（`POST /admin/weight_version`），下一批 rollout 用新权重。日志默认只打控制台，可以接 wandb 或 tensorboard。

## 接入：12 个现成 harness 与自定义 AgentFlow

| 名称 | 在沙箱里跑什么 | 免审批的方式 |
|---|---|---|
| `react` | 一次性 LLM 调用，数据类任务的默认 agent（66 个数据集里 53 个用它） | 无需 |
| `bash` | 多轮 ReAct bash 循环，沙箱任务的默认 agent | 无需 |
| `claude-code` | Claude Code CLI | `--permission-mode=bypassPermissions`，另设 `IS_SANDBOX=1` |
| `codex` | OpenAI Codex CLI | `codex exec --dangerously-bypass-approvals-and-sandbox` |
| `mini-swe-agent` | mini-swe-agent | `--yolo` |
| `opencode` | opencode-ai CLI | `--dangerously-skip-permissions` |
| `qwen-code` | Qwen Code CLI | `--yolo` |
| `kimi-cli` | Moonshot 的 kimi-cli | `--yolo` |
| `aider` | aider | `--yes --no-git` |
| `zeroclaw` | ZeroClaw | 配置成完全自主 |
| `terminus2` | Harbor 的 Terminus-2 终端 agent，最多 50 轮 | 未核对 |
| `oracle` | 不调模型，只跑任务自带的参考解 `solve.sh` | 无需 |

- 所有 CLI harness 继承 `BaseCliHarness`，流程是安装脚本、导出环境变量、写配置文件、调用。安装超时 600 秒，运行超时 1800 秒，可用 `RLLM_HARNESS_INSTALL_TIMEOUT_S` 和 `RLLM_HARNESS_RUN_TIMEOUT_S` 调整（`rllm/harnesses/cli_harness.py`）。
- **轨迹不靠解析日志**。`run()` 返回 `None`，CLI 的标准输出只是 `tee` 到 `/tmp/agent-stdout.log` 供调试；训练用的 Step 由网关的 trace 经 `trace_record_to_step` 重建。这就是"零改动接入"的实现方式。
- 自己的 agent 有三种写法：`@rllm.rollout` 包一个返回 `Episode` 的函数（评测函数用 `@rllm.evaluator`）；写一个带 `arun(task, config)` 的 AgentFlow 类；需要沙箱就继承 `SandboxedAgentFlow`。`load_agent` 的解析顺序是 `harbor:` 前缀、`~/.rllm/agents.json`、`module:attr` 导入路径、内置注册表、`rllm.agents` 入口点。

## 任务模型：Harbor 兼容的两种形态

```
形态 A：行 + 共享验证器（数学、选择题）    形态 B：每目录一个任务（Harbor 沙箱式，SWE 类）
my-math/                                my-swe/
├── dataset.toml   # 验证器、指令模板     ├── dataset.toml     # 数据集级默认值
├── instruction.md.tpl                  └── fix-sort-bug/
└── data/test.jsonl # 一行一个 Task          ├── task.toml  # 每个任务的配置
                                            ├── instruction.md
                                            ├── environment/Dockerfile
                                            ├── tests/test.sh  # 在沙箱里跑的验证器
                                            └── solve.sh       # 可选的参考解
```

- `Task` 只有四个字段：`id`、`instruction`、`metadata`、`dataset_dir`，外加可选的 `sub_dir`。它是纯数据，不带评测器引用和沙箱句柄，这些由 Runner 从磁盘配置里懒加载。数据类任务和沙箱任务走同一个 `Runner`。
- 验证器有四种声明方式：任务目录里的 shell 脚本、数据集目录里的 Python 模块、注册过的奖励函数名、导入路径；不声明时自动探测 `tests/test.sh` 和 `tests/evaluate.py`。shell 验证器把分数写进沙箱，框架按 `/tmp/rllm/reward.json`、`/logs/verifier/reward.json`、`/logs/verifier/reward.txt` 的顺序找，后两个是 Harbor 的约定。
- `rllm eval ./my-swe/ --agent oracle` 跑参考解再验证，得 1 分说明任务可解，不得分说明任务本身坏了。数据集构建者用它在上千个实例发布前做冒烟测试。
- 用户隔离是可选项：在 `task.toml` 里把 agent 设成 `agent` 用户、验证器设成 `root`，框架会把 `/logs/verifier`、`/tmp/rllm`、`/tests` 锁成仅 root 可写，防止 agent 自己写奖励文件。不配就没有这层保护，`local` 后端还会忽略用户设置。
- Harbor：文档说现成的 Harbor 任务包不改就能跑，`rllm eval harbor:<org>/<tasks>` 可以直接拉 Harbor 注册表里的任务，`--agent harbor:claude-code` 可以借用 Harbor 自己的 agent 运行时。依赖钉在 `harbor==0.3.0`。

## 沙箱与加速

| 后端 | 在哪跑 | 快照 | 备注 |
|---|---|---|---|
| `docker` | 本机 Docker | 无 | 不设网络和资源限制；经 `host.docker.internal` 访问网关 |
| `local` | 主机进程 | 无 | 没有隔离：复制主机的环境变量，以主机用户执行 |
| `daytona` | Daytona 云 | 有 | 空闲 30 分钟自动停 |
| `modal` | Modal 云 | 有 | 默认寿命 30 分钟，文档推荐用于训练规模 |

- **快照**：`rllm snapshot create <数据集> --backend modal` 把基础镜像和 Dockerfile 的 RUN 步骤烤成一个可以直接挂载的镜像，启动从分钟级降到秒级。键是 `rllm-env-<哈希前 12 位>`，对后端、基础镜像、RUN 步骤和安装脚本做哈希，不含任务 id，所以同一道题的一组 GRPO 采样共享一个快照。登记在 `~/.rllm/snapshots.json`，默认 168 小时过期。只有 `rllm snapshot` 会创建和销毁它。
- **预热队列**：训练时自动启用，后台线程按任务调度提前把沙箱准备好，取出前检查存活，`RLLM_WARM_QUEUE_SIZE` 和 `RLLM_WARM_QUEUE_FILLERS` 调节。**网络**：没有任何出站限制，容器用默认网络。文件靠 tar 上传，不挂载宿主目录。命令行的 `--sandbox-backend` 另接受 e2b、runloop、gke、apple-container，帮助文本注明只给 Harbor 的 agent 用。

## 训练后端与算法

| 后端 | 需要 | 权重怎么回到 agent |
|---|---|---|
| `verl` | GPU，默认配置是 1 节点 8 卡；推理用 vLLM 或 SGLang | `checkpoint_manager.update_weights(weight_version)` |
| `tinker` | Tinker 服务，不需要本地 GPU，LoRA | 保存权重给采样器，再用返回的路径建采样客户端 |
| `fireworks` | Fireworks 平台 | `WeightSyncer` 热加载 |

- 统一入口是 `rllm.trainer.AgentTrainer`（`rllm/trainer/unified_trainer.py`），按 `backend` 分发给三个 Launcher；仓库里还有一个同名的旧类，只支持 verl。主循环 `_train_batch_async` 分八段：生成、分组、拒绝采样、转格式、后端处理、算优势、更新、记指标。全异步模式另用 `TrajectoryGroupBuffer` 加 `SyncCoordinator`，示例在 `examples/fully_async/deepresearch`。
- 优势估计器有 GRPO、REINFORCE、REINFORCE++ baseline、PRPO、RLOO，对 tinker 和 verl 通用。多 agent 场景可以用 `estimator_map` 按角色各配一种。另有截断重要性采样（`tis_mode`、`tis_cap` 默认 5.0）。
- 权重之外的两种训练：on-policy 蒸馏在 `rllm/trainer/distill/` 里用反向 KL 对齐教师；SFT 由 `AgentSFTTrainer` 提供，三个后端都支持。
- 默认值：每题采样 8 次（`rollout.n`），批大小 64，最长回复 30,720 token，agent 最多 20 步；超时和超轮数的 step 不进损失。命令行的默认模型是 Qwen/Qwen3-8B，学习率 2e-5，LoRA rank 32。
- **`rllm train` 命令行只走 Tinker**（`rllm/cli/train.py` 里写死了 `backend="tinker"`，模块说明也写着"通过 Tinker 后端做 RL"）。README 说的"一个旗标切后端"只在 Python API 和 Hydra 入口上成立。

## 评测、数据与回流

- 内置 66 个数据集，多数来自 HuggingFace，按类别是 VLM 22、数学 10、选择题 10、agentic 7、代码 7、搜索 4、问答 3、指令遵循 2、翻译 1。agentic 类里有 rllm-swesmith（约 4,700 个可解的修 bug 任务，分布在 105 个 Python 仓库）、SkillsBench（91 个专家整理的任务）、DeepSWE（113 个长程任务，91 个仓库，5 种语言）和 Claw-Eval（161 个个人助理任务，LLM 裁判打分）。3 个只能评测（Claw-Eval 和 SkillsBench 的两个变体），3 个带训练划分（rllm-swesmith、r2egym 及其精简版），2 个是 HuggingFace 上的受限数据集（hle 及其搜索版）。目录数据集第一次用到时下载到 `~/.rllm/datasets/`。
- `rllm eval` 的常用参数：`--agent`、`--model`、`--concurrency`（默认 64）、`--attempts`（每题采样数，默认 1，用来算 pass@k）、`--sandbox-backend`、`--max-examples`。没有 `--base-url` 时会自动起一个本地 LiteLLM 代理，按 `~/.rllm/config.json` 里配置的 provider 路由。结果写到 `~/.rllm/eval_results/<数据集>_<模型>_<时间戳>.json`，每个 Episode 另存一份，`rllm view` 用标准库起一个本地网页来翻看。需要裁判的任务用 `rllm/eval/reward_fns/llm_judge.py` 里按评分表打分的 LLM 裁判。
- **评测到 SFT 的回流**：`rllm eval math500 --attempts 8` 采样并保存轨迹，`rllm dataset from-eval <运行目录> --filter "0 < avg < 1" --select correct` 按平均分和 pass@k 筛出"有时做对"的题并只留做对的轨迹，注册成一个 SFT 数据集，再 `rllm sft <名字> --backend tinker` 训练。这是拒绝采样（STaR、RFT）的标准做法。`design/sft-distillation.md` 里还标着"提议中"，命令已经落地。

## 安全模型

- **免审批是默认**。上表的每个 CLI harness 都以自动确认的模式启动，隔离完全依赖外层沙箱。`docker` 后端不断网、不限资源；`local` 后端干脆没有隔离。用户隔离（agent 用户加 root 验证器）是可选配置，默认不开。
- **网关没有鉴权**。`server.py` 里"加 API key 中间件"是一行 TODO。网关默认绑定在主机的可路由 IP 上；选远程沙箱时自动拉起 cloudflared 快速隧道，网关由此得到一个公开的 `*.trycloudflare.com` 地址（`rllm/hooks.py` 的 `enable_gateway_tunnel`）。
- **真实的 key 进了沙箱**。`gateway_api_key` 的注释设想公网网关会下发一个令牌、沙箱只拿到令牌，但仓库里没有任何代码设置这个令牌。没有令牌时它把主机上真实的 provider key 传进沙箱。
- **默认落盘的内容不少**：网关把每次调用的完整对话和原始请求、响应写进 SQLite；评测默认保存每个 Episode；训练时如果登录过 rLLM UI，指标和轨迹会自动流式发到托管的后端，`--no-ui` 可以关掉。

## 项目结构

```
rllm/
├── types.py               # Task、Episode、Trajectory、Step、AgentConfig
├── harnesses/ engine/     # 12 个 harness；并发引擎；trace_converter.py 把网关 trace 转成 Step
├── sandbox/ gateway/      # 四种沙箱后端、快照、预热队列；GatewayManager 与 cloudflared 隧道
├── trainer/               # unified_trainer.py、algorithms/、verl/ tinker/ fireworks/、sft/、distill/
├── eval/                  # Runner、load_agent、load_evaluator、rollout_decorator.py、reward_fns/
├── data/ tasks/ registry/ # 数据集构建器；BenchmarkLoader；agents.json 与 datasets.json
├── integrations/harbor/   # HarborRuntime、任务加载、评测器
├── cli/                   # agent dataset eval init model sft snapshot train view login
└── rllm-model-gateway/    # 独立包：FastAPI 网关，SQLite 存储
cookbooks/ examples/ docs/ # 端到端示例；71 篇文档，design/ 下有 SFT 回流的设计
```

## 技术栈

| 类别 | 技术 |
|---|---|
| 语言与依赖 | Python。`pyproject` 写 3.10 以上，README 写 3.11 以上，Tinker 相关依赖要 3.11，Harbor 要 3.12。核心依赖 pydantic、openai、datasets、litellm[proxy]、hydra-core、aiosqlite、tinker 与 tinker-cookbook；网关是独立的 FastAPI 服务 |
| 训练后端 | verl 0.8.0（加 vLLM 0.22.1、torch、Ray、flash-attn）；Tinker；Fireworks |
| CLI 与界面 | Click 加 Rich；评测查看器是标准库 http.server；托管 UI 在 ui.rllm-project.com |
| 配置与观测 | OmegaConf 与 Hydra。verl 入口用 Hydra，`rllm train` 手工拼 OmegaConf。日志可接控制台、wandb、tensorboard、mlflow |
| 检查与 CI | ruff 与 ruff-format（行宽 200）、mypy；7 个工作流，其中两个 Claude 工作流因凭据问题停用 |

## 构建与使用

```bash
uv pip install "rllm @ git+https://github.com/rllm-org/rllm.git"        # 默认带 tinker 后端；[verl] 是多卡

rllm model setup                    # 选 provider、填 key，存到 ~/.rllm/config.json
rllm eval gsm8k --agent react --max-examples 10
rllm eval ./my-swe/ --agent mini-swe-agent --sandbox-backend docker --attempts 4
rllm eval ./my-swe/ --agent oracle --sandbox-backend modal     # 冒烟测试：参考解能不能得满分
rllm train gsm8k --model Qwen/Qwen3-8B --group-size 8          # 命令行只走 Tinker
rllm snapshot create terminal-bench-2 --backend modal
rllm view                           # 翻看 ~/.rllm/eval_results

# 评测 → 筛选 → SFT
rllm eval math500 --attempts 8
rllm dataset from-eval <运行目录> --name math500-rft --filter "0 < avg < 1" --select correct
rllm sft math500-rft --backend tinker --epochs 3

uv sync --extra dev && pre-commit run --all-files   # 开发；CI 分开跑 tests/ 下的几个子集
```

## 设计权衡

1. **网关记录，而不是改 agent**：token 级数据从 vLLM 的响应字段里直接取，不做二次分词，agent 一行不改。代价是强依赖 vLLM 风格的接口，训练路径上 token id 缺失只能重发。
2. **轨迹靠位置对齐**：网关 trace 按时间顺序逐个贴回 agent 的 Step，多 agent 时靠 `trajectory.name` 区分。简单，但 agent 里若有并发的模型调用，或者名字里带冒号，分组就会错。
3. **现成 harness 全部免审批**：换来的是零配置就能跑，代价是安全性完全押在沙箱上，而默认的 Docker 沙箱不断网、不设限额。
4. **任务即纯数据**：评测和训练共用一个 `Task` 和一个 `Runner`，验证器跟着数据集走而不是写在 agent 代码里。文档说这正是重构的动机，之前两条管线各有一套任务抽象。
5. **快照的键不含任务 id**：同一环境的一组采样共享快照，命中率最高；任何镜像或安装脚本的改动都会产生新键，宁可冷启动也不命中旧的。
6. **后端可换，命令行不可换**：Python API 三个后端统一，`rllm train` 却只接 Tinker。多卡 verl 要写 Hydra 脚本，上手成本比 README 描述的高。
7. **默认值面向可信研究环境**：无鉴权的网关、公网隧道、真实 key 进沙箱。接到不可信的任务或模型之前，网关前要自己加认证，沙箱要自己断网。
8. **文档跟着代码跑**：文档说三个 harness、两个后端，注册表和依赖里是 12 个和 3 个；网关 README 说 6 个依赖，`pyproject` 里是 8 个。

## 生态与关联

- 与 [[slime]]：都是 LLM 的 RL 框架，层次不同。slime 是通用的后训练 RL 引擎，自己管训练与推理的参数同步；rLLM 建在 verl 和 Tinker 之上，专管多轮、带工具、带沙箱的 agent 轨迹怎么变成训练数据。rLLM 里取主机可路由 IP 的函数注明是"改自 slime 的 get_host_info"。
- 与 [[reef]]：都吃 Harbor 任务，都拿 Tinker 当训练后端之一。Reef 是带服务的"持续学习基础设施"，在模型前面记录调用并决定新版本是否上线；rLLM 只管"采样、打分、更新"这一个循环，没有 harness 进化，也没有激活和回滚。
- 与 [[sia]]：SIA 让一个反馈 agent 重写 agent 的代码，rLLM 让梯度更新模型的权重，两者正好是 Reef 里 harness 和权重两个抓手各自的代表。
- 与 [[openrsi]]：都训练 agent，但对象不同。OpenRSI 训练的是"会做进化搜索的元模型"，数据是 Kaggle 任务的执行轨迹；rLLM 训练的是执行任务的 agent 本身。
- 与 [[rd-agent]]：RD-Agent 做"提出假设、写代码、执行、反馈"的研发循环，rLLM 可以充当其中 RL 后训练场景的执行层；rLLM 自己不做假设生成。
- 与 [[claude-code-execution-security]]：rLLM 跑 Claude Code 时用的正是 `bypassPermissions` 加 `IS_SANDBOX=1`，把权限闸门整个关掉，那篇里讲的四层防御在 rLLM 里只剩外层容器这一层。
- 与 [[openshell]]：OpenShell 提供策略强制、凭据隔离和网络边界，rLLM 的沙箱层三样都没有，这是把它用于不可信任务前要补的缺口。
- 生态全景见 [[ai-agent-ecosystem]]。

## 相关链接

- GitHub：https://github.com/rllm-org/rllm
- 文档与官网：https://docs.rllm-project.com/ · https://rllm-project.com/（托管 UI 在 ui.rllm-project.com，需 `rllm login`）
- 引用：《rLLM: A Framework for Post-Training Language Agents》（Notion 博客，2025）；README 还引用了 DeepScaleR、DeepCoder、DeepSWE 三项前作
