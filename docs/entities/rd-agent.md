---
title: RD-Agent
created: 2026-12-18
updated: 2026-12-18
type: entity
tags: [ai, project, active, platform]
sources: ["microsoft/RD-Agent 源码浅克隆（main@484776c，2026-12-18）", https://github.com/microsoft/RD-Agent, https://rdagent.readthedocs.io/, https://arxiv.org/abs/2505.14738]
confidence: high
---

# RD-Agent

> 微软亚洲研究院（MSRA-MIIC）开源的研发自动化 agent 框架（MIT）。它把数据驱动的研发过程抽象成"R 提出假设 → D 实现并执行 → 反馈"的循环，跑在一个可持久化、可并行、可回滚的工作流引擎上。已有量化因子、数据科学 / Kaggle / MLE-bench、论文复现、LLM 微调（FT-Dojo）、RL 后训练（Agent² RL-Bench）等场景。

---

## 定位

- **是什么**：`pip install rdagent` 得到 `rdagent` 命令，每个场景一条子命令。仅支持 Linux，多数场景要求当前用户能免 sudo 跑 Docker。
- **两种角色**：🦾 Copilot 按人给的论文或报告做实现；🤖 Agent 自主提假设、看反馈、持续进化。
- **规模（2026-12-18）**：`rdagent/` 534 个 Python 文件约 6.6 万行，其中 `scenarios` 3.0 万、`components` 1.2 万、`log` 0.8 万、`app` 0.7 万；测试只有 36 个文件约 0.7 万行。PyPI 最新 1.0.0（2026-09-23），`main` 分支 HEAD 同日。

## 整体架构

```
 CLI（typer）：fin_factor · fin_model · fin_quant · fin_factor_report · general_model
              data_science · llm_finetune · ui · server_ui · health_check
        │
┌ app/          各场景入口：conf（参数，读 .env）+ loop
│
├ LoopBase + RDLoop          utils/workflow/loop.py · components/workflow/rd_loop.py
│   元类按定义顺序收集 steps → 每步成功后落快照 → 可恢复 / 可回滚 / 多 loop 并行
│   direct_exp_gen ─→ coding ─→ running ─→ feedback ─→ record
│   提出假设转实验   写代码     在环境里跑   生成反馈     写入 Trace
│
├ core/         领域模型：Scenario · Task · Experiment · FBWorkspace · Hypothesis · Trace
├ scenarios/    各场景的具体实现（提案、代码、运行、反馈）
├ components/   可复用件：agent（Pydantic-AI / MCP / RAG）· coder（CoSTEER）· knowledge（图 + 向量）
├ utils/env.py  LocalEnv · CondaEnv · DockerEnv，生成的代码在容器里执行
├ oai/          LLM 层：LiteLLM 默认后端 · JSON / 代码块解析 · SQLite 缓存
└ log/          日志单例 · __session__ 快照 · Streamlit UI · Flask 服务 + Vue 前端
```

## 核心组件

| 组件 | 要点 |
|---|---|
| `Scenario` / `Task` | 场景提供背景、数据描述、运行环境描述；任务是被实现的最小单元，`get_task_information()` 返回给 LLM 的任务说明 |
| `Experiment` | 一组子任务 + 各自的工作区；`based_experiments` 指向它所基于的前序实验 |
| `FBWorkspace` | 文件型工作区：注入文件、复制、在指定环境里执行入口脚本、checkpoint 恢复 |
| `Hypothesis` / `Trace` | 假设带理由、观察、知识等字段；Trace 是实验组成的 DAG，提供 SOTA 选择、父节点查询和从任意节点分叉 |
| `RDLoop` | 通用 R&D 循环：组装提案器、转换器、coder、runner、总结器；在三处留了用户交互钩子（初始参数、假设、反馈） |
| `LoopBase` | 工作流引擎：`steps` 由元类按方法定义顺序收集；每步一个信号量；异常可配置为"跳到某步"或"回滚整个 loop"；loop 数、step 数、总时长三种停止条件 |
| `CoSTEER` | 代码进化器：先查知识库，再多进程为每个子任务写代码，评估器逐个反馈，最后更新知识 |
| `CachedRunner` | 运行结果按全部任务描述的 md5 做缓存，任务相同的实验不重跑 |
| `oai/` | 默认 LiteLLM 后端；JSON 与代码块解析；`prompt_cache.db` 懒加载缓存；重试、超时、按环节映射不同模型 |
| `log/` | `RDAgentLog` 单例，`tag()` 上下文加 `log_object()` 落盘；`__session__/` 下按 loop 和 step 存快照 |

## 一轮 R&D 循环

1. `direct_exp_gen`：`HypothesisGen.gen(trace)` 基于历史提出假设，`Hypothesis2Experiment.convert()` 转成实验。未完成的 loop 数达到并行上限时原地等待。
2. `coding`：`Developer.develop(exp)`，通常是 CoSTEER，产出对工作区的文件修改。
3. `running`：runner 在 Docker 或 conda 环境里执行工作区入口，得到 stdout、结果和异常。
4. `feedback`：`Experiment2Feedback.generate_feedback()` 把指标、报错、代码变化总结成 `HypothesisFeedback`；若前面步骤抛了异常，直接生成否决反馈。
5. `record`：把（实验，反馈）同步进 Trace 的 DAG 与历史，供下一轮提案参考。
6. 每步成功后把整个 loop 实例落成带 HMAC 签名的 pickle，放在 `__session__/<loop>/<step>_<name>`；重启后从最新快照续跑。

## 核心概念

| 概念 | 含义 |
|---|---|
| R 与 D | 提案线（假设 → 实验）与实现线（CoSTEER）各有评估器和知识库，可以只改进实现而不动提案（improve mode） |
| Trace | 实验的历史是 DAG 而非线性列表：每个实验记录父节点，提案时可选择从任意 checkpoint 分叉，结束时选 SOTA 节点提交 |
| 知识库 | V2 把"组件"和"错误"建成无向图，既能按相似任务找成功实现，也能按相似错误找解法；V1 已标记弃用 |
| 快照与回滚 | `withdraw_loop` 加载上一轮最早的成功快照覆盖当前实例，再重启全部协程 |
| 人在环 | 三个交互钩子经 multiprocessing Queue 与 Streamlit UI 通信，人可以改假设、改反馈、给初始参数 |
| 安全序列化 | 快照是 pickle，加载前用 HMAC-SHA256 校验，密钥来自配置或 `~/.rdagent/artifact_signing.key`，不匹配就抛 `UntrustedArtifactError` |

## 场景

| 场景 | 入口 | 说明 |
|---|---|---|
| 量化（Qlib） | `fin_factor` / `fin_model` / `fin_quant` / `fin_factor_report` | 因子与模型循环进化、联合优化、从财报 PDF 提取因子 |
| 数据科学 | `data_science` | 医疗预测、Kaggle、MLE-bench；用 `DS_SCEN` 等环境变量切换场景类 |
| 论文复现 | `general_model <URL>` | 读论文抽模型结构并实现，Copilot 模式 |
| LLM 微调 | `llm_finetune` | FT-Dojo：给定 benchmark 与数据集，自动写数据处理代码和 LLaMA-Factory 训练配置 |
| RL 后训练 | `python rdagent/app/rl/loop.py` | Agent² RL-Bench：大模型驱动小模型的 RL 训练流程 |
| 自我改进 | `rdagent/app/CI/run.py` | 用自家进化框架修 ruff / mypy 报错，是项目"吃自己狗粮"的例子 |

FT-Dojo 值得单看，它最接近"agent 负责模型训练全流程"：

- 流程：看 benchmark 与原始数据集 → 生成数据处理代码与训练配置 → 快速失败校验 → 微调 → OpenCompass 评测 → 反馈进下一轮。
- 覆盖 6 个领域 19 个 benchmark：数学、专利、化学、表格问答、金融、生物。
- 工程细节：`LLaMAFactoryManager` 从 Docker 里抽训练参数供 LLM 参考；`MemoryEstimator` 按模型大小和显存估算约束；训练数据必须是 Alpaca 格式；用验证集反馈迭代，测试集只做最终报告。
- 门槛：NVIDIA GPU、Docker、Hugging Face 访问；首次运行要下载模型、数据集、LLaMA-Factory 与 OpenCompass 资产。

## 项目结构

```
rdagent/
├── app/            # cli.py 与各场景入口：qlib_rd_loop/、data_science/、finetune/llm/、rl/、general_model/、CI/
├── core/           # experiment、proposal、scenario、developer、evaluation、evolving_agent / framework、conf、serialization
├── components/     # agent、coder（CoSTEER 与各场景实现）、knowledge_management、loader、document_reader、workflow
├── scenarios/      # data_science、finetune、kaggle、general_model、qlib、rl、shared
├── utils/          # env（执行环境）、workflow（LoopBase）、agent（apply_patch 等）、repo、blob
├── oai/            # backend：LiteLLM（默认）、Pydantic-AI、已弃用的 OpenAI / Azure 直连
└── log/            # logger、storage、server（Flask）、ui（Streamlit）
web/                # Vue 3 前端，构建产物由 server_ui 托管
test/  docs/        # 36 个测试文件；Sphinx 文档源
```

## 技术栈

| 类别 | 技术 |
|---|---|
| 运行时 | Python ≥3.10（CI 测 3.10 / 3.11），仅 Linux；setuptools + setuptools-scm 管版本 |
| 入口与并发 | typer CLI；asyncio 驱动循环，重步骤可放进程池 |
| LLM | litellm ≥1.73、openai SDK、pydantic-ai-slim[mcp,openai,prefect]==1.66.0 |
| 执行环境 | docker SDK、conda |
| 数据与文档 | pandas / pandarallel、scikit-learn、pyarrow、langchain、pymupdf / pypdf、azure 表单识别 |
| 微调与评测 | LLaMA-Factory、OpenCompass；RL 场景另需 trl / vllm |
| 可观测 | 自研日志，可选 MLflow、tensorboard；prefect 做缓存 |
| 前端 | Vue 3 + Element Plus + ECharts + Vite 8 + TypeScript（`web/`），另有 Streamlit UI |
| 工程工具 | ruff、mypy、black、isort、toml-sort、pytest + coverage、Sphinx、commitlint、git-changelog |

## 构建与测试

```bash
# 安装（用户）
conda create -n rdagent python=3.10 && conda activate rdagent
pip install rdagent                      # PyPI 当前 1.0.0
# 开发：装 dev / lint / test / docs 可选依赖，按 Python 版本用 constraints 钉版本
make dev
cp .env.example .env                     # 至少配 CHAT_MODEL、EMBEDDING_MODEL 和 API key
rdagent health_check                     # 检查 Docker 与 UI 端口

# 检查与测试（CI 跑的是 make lint docs-gen test-offline）
make lint                                # mypy 和 ruff 目前只检查 rdagent/core
make test-offline                        # 不调外部 API 的测试，覆盖率门槛 20%

# 跑一个场景
rdagent llm_finetune --benchmark aime25 --benchmark-description "..." \
  --base-model Qwen/Qwen2.5-7B-Instruct --loop-n 3 --timeout 12h
rdagent ui --port 19899 --log-dir <log_path> --data-science       # Streamlit UI
```

## 设计权衡

1. **快照即全部状态**：整个 loop 实例每步 pickle 落盘，恢复和回滚都是"加载快照、覆盖实例"，实现简单。代价是必须用 pickle，所以 1.0 前后加了 HMAC 签名校验；源码注释里写明当初想用 Python 生成器，但生成器不可 pickle 才走了这条路。
2. **最后一步强制串行**：代码假定最后一步（record）负责修改全局环境，所以 `feedback` 和 `record` 的并发被固定为 1，其余步骤按 `step_semaphore` 配置并行；并行 loop 数取其中的最大值。
3. **知识库用图而不是纯向量**：V2 按"组件"和"错误"建无向图，查询时支持相交查询；代价是知识抽取本身要调 LLM。
4. **场景逻辑下沉到 scenarios/**：`components/interactor/data_science`、`components/proposal/experiments` 这类目录是空的，具体实现都在场景包里；`TODO.md` 自己也承认 components 与 scenarios 的命名没对齐。
5. **代码执行交给容器**：agent 产出的代码几乎都在 Docker 或 conda 环境里跑。代价是只支持 Linux，且依赖一个常驻的 Docker daemon。
6. **两套 UI 并存**：老的 Streamlit UI 支持全部场景，新的 Flask + Vue Web UI 尚不支持 `data_science`。Web UI 强制 `UI_SERVER_AUTH_TOKEN`，默认禁 CORS，拒绝 pickle 类上传，默认不加载历史 pickle trace。
7. **测试覆盖薄**：测试代码只有源码的约九分之一，覆盖率门槛 20%，Makefile 里注释写着目标是 80%。README 挂着 pre-commit 徽章，但仓库里没有 `.pre-commit-config.yaml`。

## 版本与成果

- 2024-08 首个版本 0.0.1；2025-05 发布技术报告（arXiv 2505.14738）与 R&D-Agent-Quant（NeurIPS 2025）；2025-11 的 0.8.0；2026-09-23 发布 1.0.0，带来 LLM 微调场景、Agent² RL-Bench 和 Web UI。
- 论文：FT-Dojo（ICML 2026）、Reasoning as Gradient（ACL 2026 Findings）、Agent² RL-Bench（arXiv 2604.10547）。
- 作者报告的结果，均非独立复现：MLE-bench 全量 30.22%（o3 提案 + GPT-4.1 实现，6 个种子），o1-preview 配置 22.4%，对比 AIDE o1-preview 的 16.9%；RD-Agent(Q) 成本低于 $10，收益约为基准因子库的 2 倍，因子数少 70% 以上。

## 生态与关联

- 与 [[agentscope]]：定位不同。AgentScope 是通用 agent 运行时，有工具级权限系统和多租户会话服务；RD-Agent 是面向研发任务的领域框架，agent 层只有很薄的一层 Pydantic-AI，Web 服务是单用户 token 鉴权。
- 与 [[openevolve]]：都是"LLM 生成候选 → 评估反馈 → 沉淀经验"的循环。OpenEvolve 进化的是单个程序，RD-Agent 进化的是"实验 + 代码"，还带假设和 DAG 历史。
- 评测用 OpenCompass，与 [[lm-evaluation-harness]] 同类；RL 场景依赖 trl / vllm，可与 [[slime]] 这类 RL 训练框架对照。
- 文档读取依赖 [[langchain]]；agent 层可选 [[prefect]] 做缓存；实验跟踪可接 [[mlflow]]。
- 生态全景见 [[ai-agent-ecosystem]]。

## 相关链接

- GitHub：https://github.com/microsoft/RD-Agent
- 文档：https://rdagent.readthedocs.io/
- PyPI：https://pypi.org/project/rdagent/
- 论文：https://arxiv.org/abs/2505.14738（技术报告）、https://arxiv.org/abs/2603.01712（FT-Dojo）、https://arxiv.org/abs/2604.10547（Agent² RL-Bench）
