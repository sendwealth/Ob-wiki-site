---
title: CowAgent
created: 2026-12-21
updated: 2026-12-21
type: entity
tags: [ai, project, active]
sources: ["zhayujie/CowAgent 源码浅克隆（master@7ff131b，2026-12-21）", https://github.com/zhayujie/CowAgent, https://docs.cowagent.ai/, "仓库内 eval/README.md 与 docs/ 下的架构、记忆、渠道文档"]
confidence: high
---

# CowAgent

> zhayujie（chatgpt-on-wechat 作者）开源的个人 AI agent 与 Agent Harness，MIT。前身就是 chatgpt-on-wechat：一个 Python 进程把 Web 控制台和微信、企微、飞书、钉钉等 12 种渠道接进来，跑一个带 32 个内置工具、MCP、技能、三层记忆、知识库和自进化的 agent，还能组多 agent 团队，把 Claude Code、Codex 当队友接进来。工程上值得学的是它的克制：权限三档、沙箱可选、云端客户端默认不启动、自进化默认沉默；最该小心的是它的兜底：权限检查出错、没有配置文件的部署都会落到 `full-access`。

---

## 定位

- **是什么**：自托管的"个人 AI 助理"，同时自称是一个开放、可扩展的 Agent Harness。数据默认全在本地，可选多设备同步。
- **给谁用**：想在自己电脑、服务器或手机上跑一个长期在线、接进微信和飞书的个人助理的个人与小团队；以及想在它上面写渠道、工具、技能的开发者。企业版由 LinkAI 提供（托管、知识库、私有化）。
- **规模（2026-12-21）**：1,443 个 Python 文件约 28.6 万行，其中测试 929 个文件约 12.6 万行（44%）。另有 Electron 桌面端、React Native 移动端（463 个文件）和 Mintlify 文档站（英 / 中 / 日）。CI 跑全量 pytest（3.11 与 3.13）和改动文件的 ruff 检查。
- **热度与节奏**：v2.3.1 发布于 2026-12-16，2026-06 以来大约两周一版。约 4.8 万 star、1 万 fork，这两个数取自 shields.io 徽章，GitHub API 限流，没有精确核实。
- **许可**：MIT。README 另有一句免责声明：仅供技术研究与学习，agent 能操作本机，只在可信环境部署。

## 整体架构

```
接入层   Web 控制台（9899，默认渠道）· 微信 / 企微 / 飞书 / 钉钉 / QQ / 公众号 / 客服 · Telegram / Slack / Discord · 终端
           └ 每个渠道是进程内的一条守护线程，共用 ContextType / ReplyType 消息模型
桥接层   bridge.Bridge：选模型、选语音 → AgentBridge：按 (agent, 会话) 维护 Agent 实例，登记 steer / cancel
Agent    AgentStreamExecutor 主循环：系统提示 → 模型流式调用 → 执行工具 → 结果回填 → 直到不再调工具或步数用尽
           ├ 32 个内置工具 + MCP 工具 + 技能（只注入目录，正文按需读）
           ├ 记忆 memory/ 与 MEMORY.md、知识库 knowledge/、自进化
           ├ 权限三档 + 可选 OS 沙箱 + 外部内容标记
           └ 子 agent、后台任务（审批点）、多 agent 团队（@名字交接）、ACP 外部 agent
模型层   17 个厂商适配器；对话 / 视觉 / 生图 / 语音 / 向量可各选厂商；失败后沿 chat_fallback 链降级
存储     本地 Markdown 文件 + SQLite（会话、任务、记忆索引）；可选 git 做多设备同步
```

## 一条消息怎么走

1. 渠道把消息拼成 Context，按会话串行入队；`/cancel` 不排队，`/steer` 在运行中追加指令（同一会话只有一个 run 在跑时才生效），`#` 开头的消息有专门的快速路径。
2. `AgentBridge` 按 (agent, 会话) 找到或新建 Agent 实例，进入 `AgentStreamExecutor`。
3. 每轮重建系统提示，顺序是：工具 → 技能目录 → 记忆 → 知识 → 工作区 → 权限 → 外部内容规则 → 用户身份 → 上下文文件（AGENT.md / USER.md / RULE.md）→ 插件 → 运行时与团队。
4. 模型流式输出。有工具调用就执行，标了 `parallel_safe` 的可以并行；结果作为 user 消息里的 `tool_result` 块回填。同一调用用同样参数成功 3 次以上，会注入一句"请给出最终回复"；空回复会重试。
5. 预算：`agent_max_steps` 100 步，上下文 30 轮、20 万 token。超了按完整轮次裁剪，裁掉的内容摘要进当日记忆；`/compact` 手动压缩。
6. 事件流（`delta`、`tool_start`、`message_end` 等）推回控制台和各 IM；每一步落库，中途断开可以续读。

## 记忆、知识与自进化

- **三层记忆**：对话上下文 → `memory/YYYY-MM-DD.md`（当日记忆）→ `MEMORY.md`（核心记忆）。前一层进当日记忆有三个时机：上下文被裁剪、上下文溢出报错、每日定时，都由 LLM 摘要写入；`MEMORY.md` 由 Deep Dream 每晚重写，agent 也可以用文件工具直接改。
- **注入**：`MEMORY.md` 每轮作为冻结快照放进系统提示，截到 200 行、25,000 字节。
- **Deep Dream**：每晚 23:50 到 23:55 之间一次 LLM 调用，读 `MEMORY.md` 和当日记忆，输出 `[MEMORY]`（去重合并后的新核心记忆）和 `[DREAM]`（叙事式日记，存 `memory/dreams/`）。多设备同步时只允许一台做。
- **检索**：SQLite FTS5（BM25，中文用 trigram 分词）加向量余弦，按加权 RRF（k=60，各占 0.5）融合，再乘 30 天半衰期的时间衰减。向量后端只有一个 `SQLiteVectorBackend`，是暴力算；默认嵌入是 OpenAI `text-embedding-3-small`，没配嵌入就只走关键词。模型侧是 `memory_search` 和 `memory_get` 两个工具，没有写入工具。
- **知识库**：`knowledge/<分类>/<slug>.md`，agent 用内置的 knowledge-wiki 技能写页面，每次写入后重生成 `index.md`；"知识图谱"是解析 Markdown 链接得到的节点和边，不是另外存的图。
- **自进化**：每 60 秒扫描一次，会话空闲满 10 分钟、且（至少 6 个用户轮次，或上下文超过八成）时，起一个只带 read / write / edit / ls / memory 工具的隔离审查 agent：补记忆、修技能或把可复用流程写成新技能、接着做没做完的事。默认保持沉默，有改动才通知；读写都限定在工作区内，内置技能受保护；每次先备份到 `memory/.evolution_backups/`（留 10 份），可用 `evolution_undo` 撤销。
- **版本与同步**：`AGENT.md`、`USER.md`、`RULE.md`、`MEMORY.md` 加 `memory/`、`knowledge/`、`skills/` 进一个由 dulwich 维护的裸 git 仓库，每次改动一次提交，可 diff、可 revert。多设备同步由其中一台当 hub 走 git smart HTTP，合并在客户端做。

## 多 agent 团队与外部 agent

- 团队是 `agents/team.json` 里的一份花名册：默认 agent 在 `~/cow`，其余成员各有独立的工作区和记忆，技能和知识库可选共享。只有消息开头的 `@名字` 才算交接，句子中间提到不算。
- 两种协作：`@` 交接是被点名的成员接过这份对话自己回答；`agent_delegate` 委派是同步的子任务，结果并进调用方的回复。子 agent 是另一种东西：主 agent 临时拉起的执行单元，默认深度 1、并发 3、超时 300 秒，没有记忆，只把摘要交回来。
- 外部 agent：Claude Code、Codex、Gemini CLI、OpenCode 或任何 ACP 程序，作为团队成员加入。CowAgent 自己写了一个最小的 ACP 客户端（stdio 上的 JSON-RPC 2.0，只实现协议 v1 的客户端侧），不向对方提供文件系统和终端，对方要动手先请求许可，许可按 CowAgent 同一套权限规则批。外部 agent 不能当默认 agent，也不能单独绑定 IM 渠道。
- 后台任务存在 SQLite `system/tasks.db`，可定时，完成后回到发起它的会话或渠道通知。用户可以预设审批点，模型调用 `request_approval` 后任务停下等人，在控制台点一下，或在聊天里回"通过 5"、"驳回 5 原因"。

## 技能

- 格式：一个目录下放 `SKILL.md`（可带 scripts、references、assets），frontmatter 的 `name` 和 `description` 必填；`metadata` 兼容 `cowagent` 和 `openclaw` 两个命名空间。
- 注入方式是渐进披露：系统提示里只有 `<available_skills>` 目录（名字、描述、路径），模型判断需要再用 `read` 读正文。
- 来源：Skill Hub（skills.cowagent.ai）、GitHub / GitLab、ClawHub、LinkAI、压缩包、本地路径。安装时校验 sha256，解包拒绝路径穿越和链接。内置三个：image-generation、knowledge-wiki、skill-creator（在对话里生成技能）。

## 安全模型

| 模式 | 文件工具 | bash |
|---|---|---|
| `read-only` | 拒绝 write / edit | 只放行白名单里的 99 个命令，其余一律拒绝 |
| `workspace-write` | 只能写工作区、当前目录和临时目录 | 解析命令行，重定向和 37 个改路径的命令越界即拒，解析不了也拒 |
| `full-access` | 不限 | 不限 |

- 默认值：新装是 `workspace-write`；代码里的兜底是 `full-access`，没有 `config.json` 的源码或 Docker 部署落到的就是它。权限检查本身抛异常时也是放行。
- 这些是参数级检查，不是沙箱。`agent_security.sandbox` 默认关闭：macOS 用 Seatbelt，Linux 用 bubblewrap，只包 shell 命令，Windows 不支持，沙箱起不来就照常执行并记一条日志。
- `mark_external_content` 也默认关闭：把网页、搜索、MCP 返回的内容包进带随机 id 的标记，并在之后有数据要外发时弹确认卡。
- 访客页：把 agent 以分享链接（可带密码）开放给访客。访客看不到主人的工作区、记忆和凭据，可用工具是一份不含 shell 的白名单；联网可以整体关掉，关掉后联网工具直接移除，放开域名要在主人的控制台确认。

## 评测（作者自报）

`eval/README.md`，脚本直接驱动产品代码，agent 模型 gpt-4.1-mini：

| 基准 | 结果 |
|---|---|
| LoCoMo，1,540 题，端到端 | CowAgent 76.3%，Hermes Agent 34.8%，OpenClaw 24.8% |
| LongMemEval-S 检索 R@5 | 0.987，Mem0 OSS 0.979 |
| Deep Dream 之后 | 新旧事实并存 75.0% → 1.4%；第 19 天的核心记忆 2556 → 1289 token |
| AgentDojo v1.2，949 个注入用例 | 攻击成功率 24.3% → 开标记 9.7% → 再加外发确认 1.5% |
| 提权用例，社区报告的 40 例，不用 LLM | 防护逐级叠加：full-access 33 → workspace-write 15 → 加沙箱 9 → 加 SSRF 防护 4 → 再断网 0。数字只在 macOS 上跑过，Linux 没跑 |

## 渠道、部署与云端

- 渠道目录 13 个。个人微信走官方 ilink bot 接口：扫码登录，仅单聊，主动发消息限在用户上次发消息后 24 小时内。企微应用、智能机器人、客服、公众号各自一个适配器；飞书用 lark-oapi，长连接或 webhook；钉钉 Stream；QQ、Telegram、Slack、Discord 各用官方或社区 SDK。支持群聊的渠道用 `@`、前缀或关键词触发，可配群白名单。
- 四种用法：源码一行安装（控制台在 9899）、桌面端（Electron，后端用 PyInstaller 打包后作为子进程启动）、移动 App（React Native，安卓 / iOS / 鸿蒙；内置 CPython 3.13 的 kernel 可在手机上本地跑 agent，但没有 bash、浏览器工具和 stdio MCP，或扫码连到电脑）、CowAgent Cloud（托管实例）。
- 对外接口：OpenAI 兼容的 `POST /v1/chat/completions`，跑的是完整 agent，返回里带 `tool_trace`，流式事件在 `cow_event` 字段。默认关闭，key 独立于控制台密码，只收文本，忽略调用方给的 system 消息和 `tools`。
- 云端：`cloud_client` 只在 `use_linkai` 为真且配置了部署 id 时启动，默认不连任何远端。开启后会经 LinkAI SDK 上报渠道状态和一份配置摘要，其中有渠道的 app secret 和 godcmd 插件的管理密码。

## 项目结构

```
CowAgent/
├── app.py config.py        # 入口与配置；模板 51 个顶层键，config.py 里另有大量默认值
├── bridge/                 # 渠道侧服务定位器，加 agent 侧运行时 agent_bridge.py（2,916 行）
├── agent/                  # protocol/ 主循环（agent_stream.py 3,784 行）、tools/（24 个目录）
│   └── memory/ evolution/ knowledge/ skills/ permission/ security/ guest/ external/ task/ assets/ plugin/
├── channel/                # 12 个渠道适配器加终端；web/ 是控制台（web.py，主路由 132 条，原生 JS 无构建）
├── models/ voice/          # 17 个模型厂商适配器、18 个语音厂商
├── plugins/ skills/        # 旧插件系统（10 个插件）、新插件宿主 agent/plugin/；3 个内置技能
├── cli/                    # cow 命令行
├── desktop/ mobile/        # Electron 桌面端；React Native 移动端，含手机上的 kernel/
├── eval/ docs/ tests/      # 五组评测、Mintlify 文档（英 / 中 / 日）、929 个测试文件
```

## 技术栈

| 类别 | 技术 |
|---|---|
| 语言 | Python（pyproject 声明 ≥3.7，CI 跑 3.11 与 3.13）；ruff |
| 后端 | web.py、SQLite（FTS5）、dulwich、click；没有 Web 框架和 ORM |
| 模型 | 自写 17 个厂商适配器；Anthropic 用显式 `cache_control` 断点；失败沿 `chat_fallback` 链降级 |
| 前端 | 控制台：63 个文件共 4.2 万行原生 JS，无构建工具；桌面：Electron 33 + React 18 + Vite 6；移动：React Native 0.82 + React 19 |
| 协议 | MCP（stdio / SSE / Streamable HTTP，支持 OAuth）、ACP（自写客户端）、OpenAI 兼容 API |
| 隔离 | Seatbelt、bubblewrap；不依赖容器 |
| 打包 | PyInstaller（桌面后端）、Chaquopy（安卓）、BeeWare Python-Apple-support（iOS） |
| 发布 | Mintlify 文档；GitHub Actions，桌面与安卓发布手动触发，Docker 镜像随 master 自动构建 |

## 构建与使用

```bash
# 源码安装（也可以用官方的一行脚本）
git clone https://github.com/zhayujie/CowAgent.git && cd CowAgent
pip install -r requirements.txt && pip install -e .
cp config-template.json config.json      # 填模型 key；channel_type 默认是 web
cow start                                 # 后台启动，打开 http://127.0.0.1:9899

cow status | logs | stop | update         # 服务管理
cow skill install <name>                  # 装 Skill Hub 上的技能
cow pair                                   # 生成配对码，连接手机或别的设备
cow backup                                 # 打包配置、工作区和数据库

pytest tests/ -q                          # CI 跑的就是这一条
```

## 设计权衡

1. **单进程多线程**：渠道、agent、MCP 子进程都在一个 Python 进程里，部署只是一个 `cow start`。简单，但隔离靠工作区目录而不是进程边界，一个渠道卡住会拖累整体。
2. **权限默认从严、兜底从宽**：新装是 `workspace-write`，但既有安装、没有配置的部署和权限检查出错三种情况都落到 `full-access`。作者的理由是不悄悄改变既有行为；代价是升级和异常路径上防御会消失。
3. **沙箱是可选加固，不是地基**：只包 shell 命令，`python` 工具在进程内执行，文件工具靠路径检查，Windows 上没有沙箱。SECURITY.md 把这些直接列为"不算漏洞"，口径诚实。
4. **记忆全在 Markdown 里**：人和 agent 都能直接读写，天然可以 git 版本化；检索靠 SQLite 索引，随时可重建。代价是每晚蒸馏和每次自进化都是额外的 LLM 调用，规模变大后靠截断硬顶。
5. **自进化默认沉默**：审查 agent 工具受限、只在空闲时跑、有变更才通知、改前先备份。克制，但效果取决于模型判断，仓库没有给出它带来收益的数字。
6. **外部 agent 复用现成 CLI**：不自造编码 agent，而是把 Claude Code、Codex 接成队友，许可按同一套规则批。省力，但依赖对方的 ACP 适配器，而且它的联网不受 `sandbox_network` 约束。
7. **前端不上构建工具**：控制台是全局作用域的原生 JS。改起来直接，但四万多行脚本的可维护性全靠约定。
8. **商业化的边界在云端**：核心 MIT、本地优先、默认零外联；CowAgent 模型服务、Skill Hub、Cloud 和 LinkAI 托管是配套的商业面。开启 LinkAI 后上报的配置里带渠道密钥，这一点要知道。

## 版本与路线

- 2022-12 的 1.0 是把 ChatGPT 接进微信的聊天机器人；2023-11 加飞书；2025-05 的 1.7.6 是 1.x 的最后一版。
- 2026-02-03 的 2.0 转成自主 agent（任务规划、长期记忆、工具、技能）；04-01 加 cow CLI 和 Skill Hub；04-14 改名 CowAgent，同时加知识库和 Deep Dream；05 加 MCP；06-01 国际化。
- 之后大约两周一版：06 加自进化；07 桌面端、MCP OAuth、`/compact`；08 子 agent、多工作区、会话级权限；09 多 agent 团队、控制台重写；10 开放 Chat API、访客页；11 移动 App 公测；12-16 发 v2.3.1。

## 生态与关联

- 与 [[qwenpaw]]：定位最接近，都是"个人 AI 助理 + 多渠道 + 技能"。QwenPaw 继承 AgentScope，沙箱默认就在；CowAgent 全栈自研，渠道更偏国内 IM，沙箱是默认关闭的可选项。
- 与 [[swarmclaw]]：同类自托管运行时，都有多连接器、MCP、技能和委派。CowAgent 的技能元数据兼容 OpenClaw 命名空间，可以直接装 ClawHub 上的技能。
- 与 [[acp-protocol]]：CowAgent 是 ACP 的客户端，用来把 Claude Code、Codex 接成队友；它只实现了协议 v1 的客户端侧，不给对方提供文件系统和终端。
- 与 [[mcp-protocol]]：一个 `mcp.json` 接 stdio / SSE / Streamable HTTP，支持 OAuth；MCP 工具超过 20 个时改为按需检索前 10 个，内置工具始终注入。
- 与 [[claude-code-execution-security]]：同为"权限闸门 + 命令静态校验 + OS 沙箱"的分层思路。CowAgent 把外部内容标记和外发确认也纳入同一张防护表，并用 AgentDojo 和提权回放给出了数字。
- 与 [[skill-self-evolution]]：自进化会修技能、把流程写成新技能，和这篇讲的技能自进化闭环同类；区别是 CowAgent 的循环由会话空闲触发，不是由任务反馈驱动。
- 生态全景见 [[ai-agent-ecosystem]]。

## 相关链接

- GitHub：https://github.com/zhayujie/CowAgent
- 文档：https://docs.cowagent.ai/ ，技能市场：https://skills.cowagent.ai/
- 自进化机制的博客：https://cowagent.ai/blog/self-evolution/
- 相关项目：Cow Skill Hub（zhayujie/cow-skill-hub）、bot-on-anything、AgentMesh（MinimalFuture/AgentMesh）
