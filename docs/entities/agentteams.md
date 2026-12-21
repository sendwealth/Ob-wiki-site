---
title: AgentTeams
created: 2026-12-21
updated: 2026-12-21
type: entity
tags: [ai, project, active, platform]
sources: ["agentscope-ai/AgentTeams 源码浅克隆（main@a700aba，2026-12-20）", https://github.com/agentscope-ai/AgentTeams, https://github.com/agentscope-ai/AgentTeams/blob/main/blog/agentteams-announcement.md, https://github.com/agentscope-ai/AgentTeams/tree/main/docs/design]
confidence: high
---

# AgentTeams

> AgentScope 团队开源的"协作式多 agent 运行时平台"（Apache-2.0，前身为 HiClaw）。它自己不实现 agent，而是让一个 Manager agent 编排多个 Worker agent——每个 Worker 是一个容器，里面跑着现成的个人助理运行时（QwenPaw、Hermes、DeepSeek Harness、OpenHuman、Codex 等）。控制面是 Go 写的 Kubernetes operator，人和 agent 在 Matrix 聊天室里协作，真实密钥留在 Higress AI 网关里。

---

## 定位

- **是什么**：一支"AI 团队"的运行底座。`Worker`、`Team`、`Human`、`Manager` 都是 Kubernetes 自定义资源；普通用户一条 `curl | bash` 在本机起一套，然后在 Dashboard 或任意 Matrix 客户端里跟 Manager 对话，让它建 Worker、分任务。
- **给谁用**：想在自己的环境里长期跑一支 agent 团队的人或企业，强调审计、过程对人可见、随时可介入。
- **规模（2026-12-21）**：`agentteams-controller/` 有 358 个 Go 文件约 11.2 万行，另有 400 个测试文件约 12.6 万行；Python 约 10.5 万行，主要在 `plugins/`（6.7 万）和 `manager/`；shell 约 4.7 万行。
- **版本**：最新发布 v1.3.0（2026-12-18）。GitHub 6389 star、790 fork（2026-12-21 查询），仓库创建于 2026-02-21。
- **注意**：五个运行时目录是 git 子模块，实现在独立的 `agentteams-group` 仓库里，主仓库只钉住源码版本；安装脚本和 Dashboard 也不在本仓库。

## 整体架构

```
人 ── Element Web(:18088) / 任意 Matrix 客户端 ──┐        Dashboard(:13000，独立仓库)
                                               ▼
┌─ agentteams-controller ─────────────────────────────────────────────────
│  Higress AI 网关(:18080)   持有真实 API key 和 GitHub PAT，只给 Worker 发 consumer token
│  Tuwunel（Matrix 服务器）   每个 Team / Worker / 任务一个房间，人和 agent 都在房间里
│  MinIO                     共享文件；Worker 无状态
│  operator                  调谐 Worker · Team · Human · Manager · Loop · ModelAccessTable
└──────────────┬──────────────────────────────┬──────────────────────────────
               │ Matrix 消息                  │ 投影配置（runtime.yaml，5 秒热加载）
    ┌──────────┴───────────┐      ┌──────────┴─────────────────────────────
    │ Manager（默认 QwenPaw）│      │ Worker：QwenPaw · Hermes · DeepSeek Harness
    │ Team Leader           │      │        OpenHuman · Codex（OpenClaw 仅兼容）
    │ create / plan /       │      │ begin / submit / files_put
    │ accept / reject / complete │  │
    └──────────────────────┘      └────────────────────────────────────────
```

本地部署只有两个容器：`agentteams-controller`（基础设施和 operator 都在里面）和 `agentteams-manager`。Dashboard 是独立仓库，不在 Helm chart 里。

## 一项任务的流程

1. 人在 Matrix 房间里对 Manager 说需求。Manager 用 `create` 建主任务并指定 Leader。
2. Leader 用 `plan` 把主任务拆成节点（`assignedTo`、`dependsOn`），实际的 Task ID 由 Controller 分配。
3. Worker 收到 `task_assigned` 信号后 `begin`，做完 `submit`；要交付文件就 `files_put`，文件落在 MinIO 里共享。
4. Leader `accept` 或 `reject`（可带 `replacementSpec` 要求返工），全部通过后 `complete`。
5. 全程在房间里可见。人随时可以直接 @ 某个 Worker 下指令、停止或改向，不用经过 Manager。
6. TeamHarness 插件里同一套流程有九个状态：planned → prepared → assigned → in_progress → submitted → completed / revision / blocked / cancelled，转移表是 `plugins/teamharness/contracts/task-transitions.json`。

## 核心概念

| 概念 | 含义 |
|---|---|
| Harness | 运行时接入 AgentTeams 要满足的契约：读 `AGENTTEAMS_CONTROLLER_URL`、`AGENTTEAMS_AGENT_ROLE`（`manager` / `team_leader` / `worker`）等环境变量，镜像里带 `/opt/agentteams/harness-health`，实现 `task/v1` 协议 |
| Worker | 一个 agent 容器。`spec.runtime` 选运行时，`spec.skills`、`spec.mcpServers`、`spec.model` 配能力；`spec.state` 有 Running / Sleeping / Stopped |
| Team | 若干 Worker 加一个 Team Leader，共享一个房间；`phase` 为 Pending / Active / Degraded / Failed |
| Human | 人的资源。`permissionLevel` 1=Admin、2=Team、3=Worker；`modelAccess` 不写就是全部拒绝 |
| Manager | 不是独立镜像，是带 Manager 角色的同一份 Harness 镜像；由 Controller 投影角色、凭据、提示词 |
| 角色与权限 | admin / manager / team-leader / worker，另有持 Matrix 令牌的 human 角色：L2 只能访问可达的 Team，L3 对可达的 Worker 只读 |
| Loop | 周期性触发的循环，`loopType` 为 cron、interval（秒数）或 event |
| 状态分层 | L0 容器临时盘、L1 agent 家目录、L2 对象存储（一个桶多个前缀）、L3 控制器资源、L4 Matrix |
| 嵌入模式 | 本机部署时 controller 镜像里带一套精简的 Kubernetes：kube-apiserver 子进程加 kine 和 SQLite |

文档的概述页说有"四个声明式资源"，实际 CRD 是六种，多出 `Loop` 和 `ModelAccessTable`。

## 运行时（Harness）

| 运行时 | 定位 |
|---|---|
| QwenPaw（Python） | Manager 默认；也可做 Worker |
| Codex / Claude Code | Helm 里 `worker.defaultRuntime` 默认是 `codex` |
| Hermes（Python） | 自主编码 Worker（`hermes-worker`） |
| DeepSeek Harness（npm 包 `@deepseek-ai/dsh`） | 实验性的无头编码 Worker |
| OpenHuman（Rust） | 带原生 Matrix 的 Worker |
| OpenClaw（Node.js） | 遗留兼容；镜像停在 v1.2.8，CI 注释写明"只做手动兼容" |
| OpenCode / Qoder | 实验性，未发布 |

正式发布的 Harness 是六个：qwenpaw、hermes、deepseek、openhuman、codex、claudecode。README 给的典型搭配是用偏确定性的 OpenClaw / QwenPaw 当 Leader 拆活，用 Hermes Worker 做自主编码。`agt update worker --runtime hermes` 可以原地切换运行时。

## 设计原则与护栏

- `AGENTS.md` 列了四条设计原则：所有沟通都在 Matrix 房间里；集中式文件系统，Worker 无状态；统一凭据管理，Worker 用一个 consumer token 同时访问模型和 MCP；技能即文档。
- 另有五条护栏，带一张配额表：Token 只记账不设上限；打扰人只能走结构化的 `request_attention`，选项不超过 10 个；重试有界且幂等（Matrix 发送最多 3 次，指数退避加抖动，复用同一个 `tx_id`），耗尽即报错；长操作都有显式超时（模型首字 300 秒）；循环预算按档 simple 3 / standard 5 / full 10，超了只打标记不截断。

## 安全模型

- **凭证隔离**：真实的模型 key 和 GitHub PAT 只存在 Higress 网关。每个 Worker 拿到的是自己的 `GatewayKey` 和 Matrix 令牌；Manager 知道 Worker 在做什么，但碰不到真实密钥。
- **提示词签名**：ed25519 签名器跑在独立的 sidecar 容器里，私钥不出容器，公钥以 `AGENTTEAMS_PROMPT_ORIGIN_PUBLIC_KEY` 下发。
- **模型授权**：按人授权模型集（注解 `agentteams.io/model-grants`），可撤销。
- **技能扫描**：调用 QwenPaw 的技能扫描器。源码注释写明 Kubernetes 模式下还没实现：上传时标记 skipped，分配时跳过并告警。
- **审计**：结构化日志，加只追加的 `audit/<日期>.jsonl`。
- README 自己提醒：Worker 隔离不等于第三方技能安全，装之前要看技能的文件和命令。

## Manager 与插件

- Manager 的技能 18 个，在 `manager/agent/skills/`：worker-management、team-management、task-management、project-management、channel-management、mcp-server-management 等。创建 Worker 这类操作是技能调 `agt create worker` 完成的。
- `agentteams-manager-tools` 是一个 QwenPaw 插件（`type: tool`，要求 qwenpaw ≥ 2.2.0），注册 projectflow、taskflow、message、filesync 四个工具。
- TeamHarness 是任务协作插件，提供 9 个 MCP 工具（health、message、roomflow、filesync、artifact、projectflow、taskflow、build_review_context、task），任务历史保留最近 50 条。
- WorkerFlow 让一个 Worker 为自己的有界子任务临时派生 QwenPaw 子 agent；这些子 agent 不是团队成员，也不占房间。
- 插件有两种形态：YAML 的 `AgentTeamPlugin`（`agentteams.agentteam/v1alpha1`）和 JSON bundle。装进镜像时委托给 `qwenpaw plugin install`。

## 项目结构

```
agentteams-controller/   # Go operator：api/v1beta1（CRD）、cmd/agt（CLI）、cmd/controller、internal/（32 个包）
manager/                 # Manager 的提示词资产（SOUL.md、AGENTS.md、HEARTBEAT.md、TOOLS.md、skills/）
plugins/                 # teamharness、workerflow、agentteams-manager-tools、agentteams-matrix、agentteams-upgrade、cli、schemas
shared/lib/              # agent 进程共用的库
helm/agentteams/         # Helm chart，依赖 Higress 2.2.8
openclaw-base/           # OpenClaw 基础镜像与两份补丁（审批、统一 HITL）
worker/ qwenpaw/ hermes/ deepseek-harness/ openhuman/   # 五个 git 子模块
install/ tests/ test/ hack/ scripts/   # 安装说明、集成测试、e2e、CI 脚本
docs/design/ docs/usage/ blog/ changelog/
```

## 技术栈

| 类别 | 技术 |
|---|---|
| 控制面 | Go 1.26；controller-runtime 0.21、k8s.io 0.35；嵌入模式用 kine 加 modernc sqlite |
| 网关 | Higress（Helm 子 chart 2.2.8）：AI 路由、consumer 鉴权、模型探活 |
| IM | Tuwunel（conduwuit 的分支）加 Element Web；agent 侧用 matrix-nio |
| 存储 | MinIO（默认）或 S3 / 阿里云 OSS；Nacos 做技能与包注册 |
| 运行时 | QwenPaw、Hermes、DeepSeek Harness、OpenHuman、Codex、Claude Code；OpenClaw 仅兼容 |
| CLI | `agt`：create / get / apply / update / delete / task / project / tracing / monitoring / logs 等 |
| 测试 | Go 单测加 envtest；pytest；shell 集成测试 |
| 可观测 | OTel → OTLP → Langfuse（默认关闭）；阿里云 AgentLoop |

## 构建与测试

```bash
make build              # 构建全部镜像（不含 OpenClaw Worker）
make test               # 集成测试（会创建测试容器）
make test-quick         # 只跑 test-01 冒烟
make install-embedded   # 本机双容器安装
make local-k8s-up       # 起 kind 集群并用 Helm 部署
cd agentteams-controller && make test-unit && make test-integration   # 后者用 envtest
# Kubernetes：
helm install agentteams higress.io/agentteams -n agentteams-system --create-namespace \
  --set credentials.llmApiKey=<key> --set gateway.publicURL=http://localhost:18080
```

- CI 有 22 个工作流：PR 跑 Go 单测、envtest 和 Manager 与插件的 pytest；集成测试按 diff 规划（`hack/ci-integration-plan.py`）；另有 CRD 同步、Node 版本钉死、Harness 发布等检查。
- 发布说明不靠人手写：发 tag 时由工作流从合并的 PR 自动生成。
- 本机最低 2 核 4 GB，需要先有容器引擎。

## 设计权衡

1. **不自建 agent 运行时**：AgentTeams 只做编排和治理，agent 逻辑全在 Harness 里，同一个团队可以按角色混用运行时。代价是要维护六套适配，而且运行时之间不互转——文档写明不做 A→B 的会话或配置转换器，30 个有向组合只是回归用例。
2. **聊天室即总线**：agent 间沟通都走 Matrix 房间，没有隐藏的 agent 对 agent 调用，可见、可审计。代价是消息量和上下文消耗，所以另配 MinIO 共享文件来省 token。
3. **密钥不下放**：Worker 只有 consumer token，边界清楚；Worker 能做什么被网关路由限死，加新能力先改网关。
4. **本机与 Kubernetes 同构**：本机跑的也是真正的 kube-apiserver 加 operator，只是 etcd 换成 kine。部署形态一致，代价是资源门槛和容器引擎的依赖。
5. **任务状态机双份**：Controller 侧有 task API（plan / begin / submit / review / rework …），TeamHarness 插件里还有一套九状态的转移表。理解成本翻倍。
6. **默认路径是阿里系**：Higress、Tuwunel 分支、Nacos、AgentLoop、阿里云镜像仓库。都能换，但开箱默认如此。
7. **主仓库是装配厂**：Harness、Dashboard、安装脚本都在别的仓库。边界清楚，但只看主仓库看不全。
8. **部分设计文档原生是中文**：Harness 接入指南等先写中文再翻译，CI 里有 `translate.yml`。

## 版本与路线

- 2026-02-27 发布公告 "HiClaw: OpenClaw Evolved"，2026-03-04 开源；2026-04 v1.1.0 换成 Kubernetes 原生控制面并加入 Hermes；2026-07 v1.2.0-beta.1 完成从 HiClaw 到 AgentTeams 的改名，v1.2.0 转稳定。
- 2026-08 v1.2.1 把 Manager 和 Worker 的运行时统一到 QwenPaw 2.0.1；2026-11-30 v1.2.9 加入"AI 开发小队"，分实现、测试、独立验收三种角色；2026-12-18 v1.3.0 加入 Debate Squad，可以单独给某个 agent 下新指令或叫停它，并推出 iOS / Android / macOS 原生应用预览。

## 生态与关联

- 与 [[qwenpaw]]：QwenPaw 是默认的 Manager 运行时，也是 Worker 选项之一。AgentTeams 的插件直接写成 QwenPaw 插件（`plugin.json`），技能扫描也调 QwenPaw 的扫描器。
- 与 [[deepseek-harness]]：以实验性 Worker 的身份接入，是 README 点名的四个运行时家族之一。
- 与 [[agentscope]]：同一个团队。AgentScope 是框架，QwenPaw 是单机产品，AgentTeams 在上面加了一层多 agent 编排和治理。
- 与 [[kagent]]、[[kubernetes-crd]]：都是用 CRD 加 operator 管 agent。AgentTeams 的 CRD 更偏团队与治理（Human 的权限级别、ModelAccessTable、Loop），不只是单个 agent 的生命周期。
- vault 里那篇 K8s 原生平台对比（[[kubernetes-agent-platforms]]，2026-05 调研）没有收录 AgentTeams。
- 与 [[chatdev]]：都用角色分工模拟一支软件团队。ChatDev 是一次性的虚拟软件公司工作流，AgentTeams 是长期运行的真实容器团队，人全程在聊天室里。
- 与 [[swarmclaw]]：SwarmClaw 这类运行时自带 agent 委派；AgentTeams 把"团队"抬到平台层，运行时可替换。
- 与 [[langfuse]]：Worker 的 trace 经 OTel → OTLP 进 Langfuse，Dashboard 再查询。
- 与 [[reef]]：Reef 关注单个 agent 怎么变好，AgentTeams 关注一群 agent 怎么协作。前者缺的编排和调度，后者补上了一部分。
- 生态全景见 [[ai-agent-ecosystem]]。

## 相关链接

- GitHub：https://github.com/agentscope-ai/AgentTeams
- 设计文档：仓库 `docs/design/`（先看 `architecture.md` 和 `harness-integration-guide.md`）
- 发布公告：`blog/agentteams-announcement.md`（原名 HiClaw）
- Harness 与 Dashboard 仓库：https://github.com/agentteams-group
