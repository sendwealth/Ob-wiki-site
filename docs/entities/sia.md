---
title: SIA (Self-Improving AI)
created: 2026-12-21
updated: 2026-12-21
type: entity
tags: [ai, project, active]
sources: ["hexo-ai/sia 源码浅克隆（main@7fd04d0，2026-08-26）", https://github.com/hexo-ai/sia, https://arxiv.org/abs/2605.27276, https://pypi.org/project/sia-agent/]
confidence: high
---

# SIA (Self-Improving AI)

> Hexo 开源的"自改进 AI"框架，论文《SIA: Self Improving AI with Harness & Weight Updates》的官方实现，MIT。思路是一个固定的 meta / feedback agent 反复改写一个任务专用 agent：默认改它的代码和提示词（harness），`--focus weights` 时改为写 RL 训练脚本去调权重。整套东西只有 7,000 多行 Python，更像论文配套的脚手架：编排循环、评测器契约和提示词里的硬规矩值得学，但默认不隔离，自带的评测器也有漏洞。

---

## 定位

- **是什么**：把"让 agent 改进 agent"做成一个可复用的循环。读任务说明和一份种子代码，写出第一代任务 agent；每一代跑完评测，再由反馈 agent 看着分数和执行轨迹重写出下一代。论文的出发点是两条研究线各管一头，改 harness 的不动权重、做测试时训练的不动 harness，SIA 让同一个反馈 agent 两头都改。
- **给谁用**：想在自己的基准任务上复现或扩展这条路线的研究者。它不是平台：没有队列，没有多用户，一次运行一个任务、一个 venv、一串 `gen_n` 目录。
- **规模**：61 个 Python 文件 9,514 行，其中 `sia/` 7,358 行；测试 22 个文件 122 个用例。MIT。PyPI 包名是 `sia-agent`，要求 Python 3.11 以上。
- **状态**：最新版 0.6.0（2026-08-25），最后一次提交在 2026-08-26，之后四个月没有动静；GitHub 上没有 Release，发布靠打 tag 触发 PyPI。约 2.2k star、257 fork，这两个数取自 shields.io 徽章，GitHub API 限流，没有精确核实。

## 三个角色与一次运行

```
任务包   data/public/task.md · reference/reference_target_agent.py（种子代码）· data/private/（答案，不交给 agent）
   │
   ├ 第 1 代   meta-agent：读任务说明、种子代码、示例任务 ──▶ gen_1/target_agent.py
   │
   └ 第 n 代   目标 agent 子进程  python target_agent.py --dataset_dir data/public --working_dir gen_n
                                            └ 写提交文件，写 agent_execution.json（或每题一个文件的 agent_execution/）
              评测   python evaluate.py --gen-dir gen_n ──▶ gen_n/results.json
              记录   context.md 追加一代：指标、代码行数、一段 LLM 写的摘要
              反馈   feedback-agent：读代码 + 轨迹 + 分数 + context.md ──▶ gen_{n+1}/improvement.md 和 target_agent.py
```

1. 解析 profile，建 `runs/run_{id}/`：目录已存在就直接退出；建一个 venv（有 `uv` 用 `uv`），装上基线包。
2. meta-agent 在 `gen_1/` 里工作，最多 20 轮，提示词存到 `meta_agent_prompt.txt`。它的工具是读写文件加 bash。
3. 每一代先安装 agent 自己写的 `requirements.txt`（如果有），再把目标 agent 当普通 Python 脚本跑，输出合并进 `target_agent_stdout.log`。目标 agent 崩了不中止，带着失败信息进反馈。
4. 跑评测脚本，超时 600 秒；然后往 `context.md` 追加一代记录，第二代起会额外调一次 meta 模型写 2 到 4 句变更摘要。
5. 不是最后一代就起反馈 agent，在 `gen_{n+1}/` 里工作。它拿到的上下文有当前代码、`task.md`、`results.json` 全文、轨迹预览（单文件截到 1,000 字符，多轨迹只给前 3 条）、最后 10 行输出。
6. 跑完在 `context.md` 末尾写总结：最佳一代按名为 `accuracy` 的指标选，这个键是写死的。

## 两种改进焦点

- **harness（默认）**：目标 agent 是一段普通 Python 脚本，直接调用 profile 指定的模型 API。反馈 agent 改的是它的提示词、流程、工具调用和重试逻辑。
- **weights**：meta-agent 改为生成 `train.py`。提示词规定只能用 tinker-cookbook 的组件（Env、EnvGroupBuilder、RLDataset、RLDatasetBuilder），训练循环交给 `tinker_cookbook.rl.train.main()`，不许自己写训练代码，不许模拟模型回复；奖励用任务自带的 `evaluate.py` 算。需要 `TINKER_API_KEY`；rollout 代码的执行沙箱默认是 Modal，也可换成本地 Docker 跑的 SandboxFusion。venv 会多装 vllm、tinker 和 tinker-cookbook 的 nightly。反馈 agent 可以写一个 `COMPLETED` 文件让循环提前结束。

## 提示词里的硬规矩

- 目标 agent 必须接受 `--dataset_dir` 和 `--working_dir`，只能读前者、只能写后者；只用 profile 指定的那一个模型；不许写死数据路径；每次 API 调用超时不超过 60 秒，最多重试 2 次。
- 反馈 agent 必须只产出两个文件：`improvement.md`（分析和改进计划）和新的 `target_agent.py`，`requirements.txt` 是唯一例外。提示词反复强调"不要针对这个任务优化""关注 agent 的结构"。
- 这些规矩只写在提示词里，编排器不检查。

## 任务包与评测器

| 内置任务 | 内容 | 评测要点 |
|---|---|---|
| `gpqa` | 198 道研究生水平的选择题 | 准确率的分母只算已作答的题，缺失和无效答案单独计数，不扣分 |
| `lawbench` | 913 个中文刑事案件描述，预测 191 个罪名之一，另带 5,332 行训练数据 | 缺失预测记为错误，准确率按全部样本算，并输出每类准确率 |
| `longcot-chess` | 50 道国际象棋题：三步最佳走法和 100×100 的马步路径 | 列表答案不比顺序 |
| `spaceship-titanic` | Kaggle 二分类，由 MLE-Bench 导入 | 没有 `evaluate.py`，编排器跳过评测 |

- 评测契约很简单：编排器用 run 的 venv 执行 `python evaluate.py --gen-dir gen_n`，脚本自己找提交文件、对着 `data/private/` 打分，把结果写到 `gen_n/results.json`。整个 JSON 原样进反馈提示词。
- `docs/evaluator_design.md` 把这件事讲得很清楚：SIA 优化的是评测器写进 `results.json` 的任何信号，所以评测器就是任务规格。它给了一份清单：私有答案别泄漏进提示词和日志，显式惩罚缺失和无效提交，加切片指标。
- 清单和自带评测器并不一致：GPQA 的评测器不罚缺失答案，一个学会跳过难题的 agent 不会因此吃亏。
- 自带任务三件套是 `data/public/`、`data/private/`、`reference/`，外加可选的 `SAMPLE_TASK_DESCRIPTIONS.md`。`python -m sia.prepare_mlebench_dataset -c <比赛>` 能从任意 MLE-Bench 比赛生成任务包。

## 安全模型

- 默认 `--sandbox none`：目标 agent 是主机上的普通子进程，继承全部环境变量（包括各家 API key），在用户权限范围内能读能写。`data/private/` 只是约定：编排器只把 `data/public` 作为 `--dataset_dir` 传进去，私有目录就在它旁边。
- `--sandbox docker`：`python:3.11-slim`，`--network none`，限 2 GB 内存、2 核；`data/public` 只读挂到 `/data`，当代目录读写挂到 `/work`，只额外传一个 `SANDBOX_URL`。
- meta / feedback agent 这一侧没有沙箱。Claude 实现用 Claude Agent SDK 的 `permission_mode="bypassPermissions"`，工具是 Bash、Read、Write、Edit、Glob；OpenHands 实现给 Terminal 和 FileEditor；PydanticAI 实现给 `write_file`、`read_file`、`bash`。
- agent 写的 `requirements.txt` 会原样装进 run 的 venv。实时控制台默认只绑 127.0.0.1，没有鉴权。

## 配置：profile 与 provider

- provider 是"端点加凭证"：`client_kind`（anthropic / openai / google）、`base_url`、`api_key_env`。内置 7 个：anthropic、gemini、openai、together、nebius、openrouter、tinker（Tinker 走 OpenAI 兼容接口）。
- profile 按角色分两种。meta 的 profile 带 `agent_impl`（claude / openhands / pydantic-ai）、模型和 provider；target 的 profile 没有实现，只有模型、provider 和 `agent_reference`，因为目标 agent 是生成出来的代码。`claude` 实现只接受 anthropic 的 provider，配错了加载时就报错。
- 内置 11 个 profile。默认的 `default-meta` 是 Claude Haiku 跑 claude 实现，`default-target` 是 `claude-haiku-4-5`；`openrouter-meta` 和 `openrouter-target` 用一把 OpenRouter key 覆盖两边。自己的 profile 放进 `./profiles/`、`./providers/` 即可，不用改代码。

## 项目结构

```
sia/
├── orchestrator.py        # 主循环：run_generation、反馈上下文、Docker 沙箱、main
├── cli.py config.py       # 参数解析；全部默认值集中在 Config
├── prompts.py             # 960 行：meta、feedback、weights 三套提示词
├── context_manager.py     # 维护 context.md
├── agent_impls/           # claude / openhands / pydantic_ai 三个 runner 和注册表
├── profiles.py providers.py config_files.py api_keys.py agent_reference.py
├── layout.py run_setup.py results.py io_utils.py logging_setup.py
├── prepare_mlebench_dataset.py
├── web/                   # FastAPI 控制台：server.py 8 条 GET 路由，runs.py 解析，static/index.html 570 行原生 JS
├── defaults/              # 11 个 profile、7 个 provider
└── tasks/                 # 四个任务和 _shared/ 模板
```

## 技术栈

| 类别 | 技术 |
|---|---|
| 语言 | Python 3.11 以上；ruff 和 ty 做检查 |
| 依赖 | 硬依赖 numpy、pandas、scikit-learn、fastapi、uvicorn、pydantic 和 `claude-agent-sdk`；OpenHands、PydanticAI 是可选项 |
| meta agent | Claude Agent SDK、OpenHands SDK、PydanticAI 三选一 |
| 权重训练 | tinker-cookbook（nightly）加 Tinker API；vllm；Modal 或 SandboxFusion |
| 隔离 | Docker，可选 |
| 控制台 | FastAPI 加单个 HTML，无构建 |

## 构建与使用

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install 'sia-agent[claude]'            # 或 [openhands]，多厂商
export ANTHROPIC_API_KEY="..."

sia run --task gpqa --max_gen 5 --run_id 1 # 默认 3 代；产物在 runs/run_1/gen_n/
sia run --task gpqa --sandbox docker       # 目标 agent 进容器、断网
sia web                                    # 看 ./runs，127.0.0.1:8000

# 换目标模型：一把 OpenRouter key 同时供 meta 和 target
export OPENROUTER_API_KEY="..."
sia run --task lawbench --meta-agent-profile openrouter-meta --target-agent-profile openrouter-target

# 权重模式
export TINKER_API_KEY="..." MODAL_TOKEN_ID="..." MODAL_TOKEN_SECRET="..."
sia run --task gpqa --focus weights --training_sandbox modal

# 开发
pip install -e ".[dev]" && pytest tests/ -v && ruff check sia/ tests/ && ty check sia/
```

## 设计权衡

1. **改进者自己不变**：meta / feedback agent 默认是最便宜的 Haiku，提示词固定，所有改进都落在目标 agent 上。循环简单、可复现，但没有"改进者越改越会改"这一层。
2. **目标是脚本，不是引擎里的实例**：目标 agent 只是一段调用模型 API 的 Python，任何厂商都能接，每一代都是独立子进程、独立目录。代价是默认没有隔离，读写范围只靠提示词约束。
3. **反馈信号很薄**：进提示词的只有分数全文、1,000 字符的轨迹预览和最后 10 行输出，完整日志要反馈 agent 自己用工具去读。这压住了上下文长度，但反馈 agent 懒一点就会漏掉关键报错。
4. **评测器就是规格**：文档对这点的认识很到位，自带的评测器却没有照做。在 SIA 上跑自己的任务，先审评测器，再跑循环。
5. **权重训练外包给 tinker-cookbook**：提示词禁止自写训练循环，保证了 `train.py` 能跑通，代价是绑定 Tinker，外加 Modal 或一个要 40 GB 磁盘的本地沙箱镜像。
6. **依赖也是进化对象**：`requirements.txt` 放在 reference 里，反馈 agent 可以逐代改，每代重装。灵活，但等于让模型决定往环境里装什么。
7. **`context.md` 是跨代记忆**：每代一段指标对比加一段 LLM 摘要，反馈提示词会引用它。多一次模型调用，换来一条看得见的演进线。
8. **默认值面向可信环境**：不沙箱、`bypassPermissions`、继承环境变量，SECURITY.md 也直言这是给可信研究环境用的。接外部任务或不可信模型之前，`--sandbox docker` 是底线。

## 版本与路线

- PyPI 首发 0.1.1 是 2026-05-20，论文 2026-05-26 上 arXiv。之后 5 月底出 0.2.x，6 月初从 0.3.0 到 0.5.1 密集发了四个版本，8 月 25 日发 0.6.0。
- 0.6.0 之后没有新版本，最后一次提交是 2026-08-26 的一个 Windows 路径修复。
- 文档滞后于代码：`docs/configuration.md` 列的内置 provider 和 profile 各只有 6 个，实际是 7 个和 11 个。

## 结果（论文与 README 自报）

| 领域 | 相对自己的基线（README） | 相对此前 SOTA（论文摘要） |
|---|---|---|
| LawBench 罪名分类 | 提升 56.6% | Top-1 准确率 70.1% 对 45%，高 25.1 个百分点 |
| GPU kernel（TriMul） | 运行时间减少 91.9%，图注写 14 倍加速 | 快 12.4%，1,017 对 1,161 微秒 |
| 单细胞 RNA 去噪 | 提升 502% | 高 20.4%，0.289 对 0.240 |

- 论文的结论是两头一起改，在三个领域都好于只改 harness。README 还有一张 MLE-Bench Hard 的图，图注说各代都排第一，但摘要里没有这项。
- 这些数字未经独立复现。论文里的 GPU kernel 和去噪两个任务不在仓库里，内置任务里只有 `lawbench` 对应论文的一个领域。去噪那项的 MSE_norm 是 0.289 对 0.240 却记为提升，指标方向以论文为准，仓库里没有定义。

## 生态与关联

- 与 [[rd-agent]]：同一类"写代码、执行、看反馈、再改"的循环。RD-Agent 的对象是研发假设和代码库，自带可恢复的执行循环；SIA 的对象是单个任务 agent 的脚本，一代的流程只有一百多行。
- 与 [[openevolve]]：都是对程序做迭代搜索。OpenEvolve 是显式的进化算法加程序库；SIA 是让一个 LLM 读懂上一代的失败后整体重写，每代只有一个候选。
- 与 [[openrsi]]：方向相反的呼应。OpenRSI 训练 Frontis-MA1 这个"会做进化搜索的模型"，搜索框架固定；SIA 的改进者固定，只改被改进的一方。两者互补：把 SIA 的反馈 agent 换成专门训练过的元模型，正是 OpenRSI 的主张。
- 与 [[reef]]：都把 harness 和权重当成同一闭环里的两个抓手。Reef 是带队列和服务的学习闭环基础设施，训练后端里也有 Tinker；SIA 只是一个单机脚本，胜在读一遍就能看懂全貌。
- 与 [[claude-code-execution-security]]：SIA 默认的 meta agent 就是 Claude Agent SDK，但用的是 `bypassPermissions`，Claude Code 自己那套权限闸门和沙箱在这里全部关掉。
- 生态全景见 [[ai-agent-ecosystem]]。

## 相关链接

- GitHub：https://github.com/hexo-ai/sia
- 论文：https://arxiv.org/abs/2605.27276
- PyPI：https://pypi.org/project/sia-agent/
- 文档：仓库内 `docs/`（architecture、configuration、walkthrough、evaluator_design、troubleshooting）和 `EVALUATION_GUIDE.md`
