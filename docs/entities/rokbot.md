---
title: RokBot
created: 2026-12-30
updated: 2026-12-30
type: entity
tags: [product, project, ai, platform, active]
sources: [本地源码 /home/rowan/Projects/rokbot (main@f8b0e624), docs/ARCHITECTURE.md, README.md, box/PROTOCOL.md]
confidence: high
---

# RokBot

> 自研（cleanroom）的自托管**多 Bot AI 操作系统**：每个 Bot 拥有独立人设、持久 Markdown 记忆、专属模型路由（API Key + OAuth 热加载 + 最多 12 级 fallback）和可选沙箱 Linux 云电脑；控制平面 `@rokbot/host` 与执行后端 `box` 彻底分离，六端原生客户端（Web/macOS/Windows/Linux/iOS SwiftUI/Android Compose）。AGPL-3.0 + No Claude Exclusion Rider。当前版本 0.3.8。

---

## 核心价值主张

| 维度 | 说明 |
|---|---|
| 定位 | "私有、常驻你服务器的 AI 团队"——不是薄 chat wrapper，而是完整的多 Bot 工作空间 |
| 自托管 | 从 1C/512MB 小 VPS 到多机算力池都可跑；所有核心 AI 能力在每种模式下 100% 可用，Bot 可在线混用不同模式 |
| 多 Bot | 每 Bot 独立 persona、磁盘记忆（`agents/<id>/memory/profile.md`，同步 SQLite + FTS5）、模型路由与用量账本 |
| 模型路由 | 多 Provider、API Key 与 OAuth 凭证、路由热生效、12 级 fallback、quota 感知 |
| 云电脑 | `box` 沙箱化 Linux 桌面（Xvfb + noVNC），Bot 可真实操作 GUI（CUA）、语音、屏幕接管 |
| 原生体验 | 六端原生客户端 + 实时语音 + RBDELTA1 增量更新 + 插件市场，"对标 Grok Bot 的打磨水准" |

## 整体架构

```
┌─ 共享基础 ─────────────────────────────┐
│ @rokbot/protocol  Zod schema / HTTP+SSE SDK / 深链解析 │
│ @rokbot/design-tokens  tokens.json → CSS / Kotlin / Swift │
└──────────────────────────────────────┘
┌─ 服务端 ────────────┐   ┌─ 执行环境 ───────────┐
│ @rokbot/host        │   │ box (boxd)          │
│ Node22 + TS + SQLite│◄─►│ Linux 桌面容器       │
│ kernel + server     │rokbot-box/v1│ Xvfb + noVNC      │
└─────────────────────┘   └─────────────────────┘
┌─ 客户端 ───────────────────────────────┐
│ web-ui(React19) desktop(Electron)      │
│ android(Compose) ios(SwiftUI)          │
└───────────────────────────────────────┘
│ Cloudflare Workers + R2：分发 + RBDELTA1 增量更新 + 206 续传 │
```

## 核心组件

### `packages/host` — 控制平面 + Agent Kernel
- **server/**：HTTP/SSE/WS 服务（`/local/*`、`/api/*`、`/aiserver.v1.RokBotService/*`、`/events` SSE、`/local/voice/realtime` 实时语音）、admin UI（服务端内嵌生成）、VNC/noVNC 中继、Tailcat 隧道、更新分发。
- **kernel/**（~3.5 万行 TS，最核心）：`kernel.ts`（1286 行）+ `turn-*` 系列把一次对话拆成 queue → dispatch → execution → steps → tool-batch → stream → delivery → wrap-up 的完整生命周期；`router-*` 多级模型路由决策；`engine/` 是 agent 执行引擎（记忆引擎 memory-engine/memory-extractor、压缩 compaction/micro-compaction/idle-compaction、循环检测 loop-detector、验证门 verification-gate、子代理 subagent-runtime、工作流 workflow-engine、计划模式 plan-mode、worktree 隔离）；`tools/` 内置工具（box CUA、GUI、批文件、content subagents、PDF/浏览器插件执行器等）；另有 ACP（外部 agent 一级能力）、Magpie、Oasis 浏览器、OAuth 提供商与配额、语音桥接、群组编排（group-orchestrator）、定时调度 scheduler。
- **storage/**：better-sqlite3 + 每 Bot 磁盘记忆 + FTS5 检索。
- 依赖极简：better-sqlite3、ws、esbuild、@vmprint 系列（自研文档渲染引擎），无重框架。

### `box` (`boxd`) — 执行后端
- 独立容器化 Linux 桌面守护进程，实现 `rokbot-box/v1` 协议（`box/PROTOCOL.md`）。
- 端口分工：1337（exec/fs）、1339（窗口/GUI 控制）、6080/6081（noVNC 画面流）、14001+（多开 Fork 实例）。
- Docker Compose 一键起，GHCR 预构建镜像。

### `tailcat` — Go 写的内网穿透（桌面/移动端连自托管 Host）

### `cloudflare/updates-cdn` — R2 + Workers 全端更新分发
- `scripts/publish-cf-release.mjs` 构建并验证 RBDELTA1 差分补丁；各端经 `/android.json`、`/mac.json` 等 manifest 检测更新。

### 插件系统
- `plugins/`：官方插件（agent-notes、agy-remote-desktop、coding-workbench-desktop）+ registry.json 市场机制；Plugin Platform v3 含 plugin_state、declarative state.*、iframe bridge。

## 核心概念

1. **Bot / Agent**——persona + 持久记忆 + 专属路由的独立单元，`agents/<id>/` 目录为记忆真相源
2. **Turn 生命周期**——turn-queue/dispatch/execution/steps/stream/delivery/wrap-up 全链路拆分，每段独立模块
3. **Router**——模型路由决策层：profile、probe、decision、credentials、fallback 链、pricing 账本
4. **Box / CUA**——沙箱电脑即工具：exec/fs 通道 + GUI 控制通道 + noVNC 画面流
5. **RBDELTA1**——自研二进制差分增量更新格式，跑在 Cloudflare R2/Workers 上
6. **Tailcat**——自研隧道，让移动端/桌面端穿过 NAT 连自托管 Host

## 数据流（一次对话）

1. 客户端经 REST/SSE/WS 发消息到 Host
2. `turn-queue` 入队 → `prompt-dispatch` / `prompt-assembler` 组装上下文（含记忆、附件、prefix-cache）
3. `router` 决策选择模型路由（OAuth/API key、quota、fallback）
4. Provider 流式返回 → `turn-stream` 增量推送到客户端（SSE）
5. 工具调用经 `approval-coordinator`（路径访问审批）与 `tool-journal`，复杂工具交给 Box（exec/GUI）或子代理执行
6. `engine/` 并行做上下文维护：micro-compaction、记忆抽取、loop 检测、observation 剪枝
7. `turn-wrap-up` 落库 SQLite + 更新磁盘记忆 + 用量账本

## 项目结构

```
rokbot/
  packages/protocol    共享 Zod schema + HTTP/SSE SDK + 深链
  packages/design-tokens  tokens.json 单一真相源 → CSS/Kotlin/Swift
  packages/host        Host 服务端 + Agent kernel（Node22+TS+SQLite）
  packages/web-ui      React 19 + Vite + Zustand
  desktop/             Electron 封装 + 托盘 + CUA + 自动更新
  android/             Kotlin Compose 原生
  ios/                 SwiftUI 原生
  box/                 boxd 沙箱云电脑（rokbot-box/v1）
  tailcat/             Go 内网穿透
  cloudflare/          Workers + R2 更新 CDN
  plugins/             官方插件 + 市场 registry
  scripts/             发布脚本（publish-cf-release.mjs 等）
  spec/                API_CONTRACT.md / UX_SPEC.md
  docs/                ARCHITECTURE / DEPLOYMENT / PLUGINS / releases/*
```

## 技术栈

| 类别 | 技术 |
|---|---|
| 后端 | Node ≥22、TypeScript、ESM、esbuild 打包单文件 CLI |
| 存储 | better-sqlite3 + FTS5 + 磁盘 Markdown 记忆 |
| 协议 | REST / SSE / WebSocket；Zod + JSON Schema |
| Web | React 19、Vite、Zustand |
| Desktop | Electron |
| Android | Kotlin、Jetpack Compose |
| iOS | SwiftUI |
| Box | Docker、Linux、Xvfb、noVNC |
| 隧道 | Go（tailcat） |
| 分发 | Cloudflare Workers + R2、RBDELTA1 差分、GitHub Actions 混合发布（Apple 端本地构建） |
| 文档渲染 | @vmprint/* 自研系列 |

## 构建与测试

```bash
pnpm install
pnpm build          # 全 workspace 构建
pnpm typecheck
pnpm test           # vitest（host: test:source / test:cli 分离）
pnpm --filter @rokbot/host bench          # host 基准
cd box && docker compose pull && docker compose up -d   # 云电脑
npx rokbot          # 零依赖全屏 TUI 安装器
```

## 设计权衡

1. **控制平面/执行后端分离**（host vs box）——换来任意规模伸缩（512MB VPS → 算力池）与在线混用模式，代价是两套进程 + 自定义 `rokbot-box/v1` 协议要维护
2. **每 Bot 磁盘 Markdown 记忆 + SQLite 双写**——Markdown 是人可读可编辑的真相源，SQLite/FTS5 提供检索，代价是同步与迁移逻辑（旧 `log/*.md` 仅迁移时合并）
3. **Kernel 极度模块化拆分**（90+ 文件、turn-* 全生命周期分段）——单文件都不超 1600 行、可测试性好，代价是理解成本高、跨文件跳转多
4. **自研而非复用**（Tailcat 隧道、RBDELTA1 差分、@vmprint 渲染、box 协议）——零供应商锁定 + 端到端体验可控，代价是全栈都要自己养
5. **AGPL-3.0 + No Claude Rider**——网络 copyleft 保开源，但用排除性附加条款限制特定商业用途；另售商业授权
6. **混合发布架构**——非 Apple 端 GitHub Actions，Apple 端本地构建合并入同一 Release/R2 通道：规避 macos runner 稀缺、Apple 密钥不出本机

## 相关链接

- 官网/Demo: https://rokbot.cosfoc.com
- GitHub: https://github.com/hongfaqiu/rokbot
- iOS TestFlight: https://testflight.apple.com/join/fkxkCeAz
- 本地仓库: /home/rowan/Projects/rokbot

## 关联

- [[ai-agent-ecosystem]] — 多 Bot agent 生态版图中的自托管路线
- [[mcp-protocol]] — kernel 的 MCP（`kernel/mcp/`）能力对应的标准
- [[agentscope]] — 另一种生产级 agent 框架：框架库 vs RokBot 的完整产品化 OS
- [[agent-sandbox]] — Box 沙箱设计可对照的沙箱方案
