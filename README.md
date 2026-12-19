# Clipulse

简体中文 · [繁體中文](./README.zh-TW.md) · [English](./README.en.md) · [日本語](./README.ja.md) · [Русский](./README.ru.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [한국어](./README.ko.md)

[![Beta Checks](https://github.com/Boulea7/Clipulse/actions/workflows/beta-checks.yml/badge.svg)](https://github.com/Boulea7/Clipulse/actions/workflows/beta-checks.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-0f766e.svg)](./LICENSE)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-1d4ed8.svg)](./pyproject.toml)
[![Node 22.12+](https://img.shields.io/badge/node-22.12%2B-111827.svg)](./package.json)

Clipulse 把编程助手的钩子和插件事件汇总到自托管的 SQLite 数据库。你可以在仪表盘里查看工作和等待时间、文件改动、语言和模型分布，也可以只公开 README 徽章。

| 支持级别 | 工具 | 示例配置 |
| --- | --- | --- |
| 当前一等支持 | [`Claude Code`](./packages/adapter-claude/README.md) · [`Codex`](./packages/adapter-codex/README.md) | [Claude](./packages/adapter-claude/hooks/hooks.json) · [Codex](./packages/adapter-codex/examples/hooks.json) |
| 实验支持 | [`Gemini CLI`](./packages/adapter-gemini/README.md) · [`OpenCode`](./packages/adapter-opencode/README.md) | [Gemini](./packages/adapter-gemini/examples/.gemini/settings.json) · [OpenCode](./packages/adapter-opencode/examples/clipulse.ts) |

默认发送项目根目录的哈希标识、工具和模型名称、时间戳及汇总计数。原始本地路径、源码、提示词和会话原文留在本机。

## 在本机记录第一次会话

在仓库根目录打开两个终端。需要 Node.js 22.12+、npm 10+、Python 3.12+ 和 uv。

<details>
<summary>让编程助手协助安装</summary>

> 阅读 README.md 和 docs/self-hosting-and-integration.md，按快速开始在本机安装，执行迁移并验证示例会话。 修改环境或启动服务前先确认。只报告脱敏命令、待替换变量和验证结果，不创建发布或标签。

</details>

终端 A 构建稳定版适配器并启动 API。先为下面三个占位值分别准备不同的随机密钥。

```bash
npm run bootstrap:self-hosted:stable
export CLIPULSE_DATABASE_URL="sqlite+pysqlite:///$(pwd)/clipulse.sqlite3"
export CLIPULSE_STATE_DIR="$PWD/.clipulse-private/state"
export CLIPULSE_DASHBOARD_TOKEN="replace-with-a-random-dashboard-token"
export CLIPULSE_API_BEARER_TOKEN="replace-with-a-random-api-token"
export CLIPULSE_SESSION_SECRET="replace-with-a-long-random-session-secret"
uv run clipulse-migrate upgrade "$CLIPULSE_DATABASE_URL"
uv run clipulse-api --host 127.0.0.1 --port 8000
```

终端 B 使用与 A 相同的 API 令牌。健康检查应返回 204。下面的命令只在内存中把示例改为当前目录和时间。

```bash
export CLIPULSE_API_URL="http://127.0.0.1:8000"
export CLIPULSE_API_BEARER_TOKEN="reuse-the-token-from-terminal-a"
export CLIPULSE_STATE_DIR="$PWD/.clipulse-private/state"
export CLIPULSE_DATABASE_URL="sqlite+pysqlite:///$(pwd)/clipulse.sqlite3"
curl -i "$CLIPULSE_API_URL/healthz"
node -e '
  const event = require("./packages/adapter-codex/examples/smoke/session-start.json")
  event.cwd = process.cwd()
  event.event_time = new Date().toISOString()
  console.log(JSON.stringify(event))
' | node packages/adapter-codex/dist/cli.js
```

打开 [本机仪表盘](http://127.0.0.1:8000/)，用 `CLIPULSE_DASHBOARD_TOKEN` 登录，确认出现 Codex 会话。单个启动事件可能还没有累计时长。要持续采集，请按上表配置对应工具。

## 检查投递并查看报表

`/healthz` 只说明服务存活。若看不到会话，用 `/api/v1/status` 检查运行配置，再从终端 B 检查采集器和待发队列。报表直接读取同一个 SQLite 数据库。

```bash
node packages/collector-core/dist/cli.js doctor
node packages/collector-core/dist/cli.js pending
uv run clipulse usage session
uv run clipulse usage daily --json
uv run clipulse usage weekly --compact
uv run clipulse usage monthly --since 2026-05-01 --until 2026-05-20
uv run clipulse usage blocks
uv run clipulse usage statusline
uv run clipulse sources status
```

`sources status` 只检查目录和文件数量，不读取会话内容。旧事件缺少用量或费用时仍可统计时长。[报表与 PWA](./docs/usage-reports-pwa-menubar.md)介绍可选字段和离线缓存。离线只缓存静态界面。[macOS 菜单栏应用](./docs/menubar-macos-p0.md)默认仅连接本机，尚未轮询的配额风险显示为 `unknown`。

诊断仪表盘兼容性时请核对 [`/contracts/dashboard-compat.v1.json`](./contracts/dashboard-compat.v1.json)。 运行 `npm run smoke:stable` 检查稳定版。实验适配器需要先运行 `npm run build`，再执行 `npm run smoke:experimental`。

<details>
<summary>构建并检查发布文件</summary>

```bash
npm run check:py-build
npm run check:package:stable
node scripts/release-assets.mjs manifest
node scripts/release-assets.mjs checksums
npm run check:release-assets:stable
```

</details>

## 输出示例

当你设置了 `CLIPULSE_ENABLE_PUBLIC_READS=1` 和 `CLIPULSE_PUBLIC_BASE_URL` 之后，`/api/v1/public/readme/top-language` 会返回一段可以直接贴到其他项目 README 的 Markdown。

```md
![Clipulse Top Language](https://clipulse.example/api/v1/badges/top-language.svg)
```

同一套 公开路由也提供 `today-time` 和 `this-week-time`。

## 文档入口

[部署与接入](./docs/self-hosting-and-integration.md) · [架构](./docs/architecture.md) · [发布与打包](./docs/release-and-packaging.md) · [Python 安装包](./README.package.md) · [贡献指南](./CONTRIBUTING.md) · [更新日志](./CHANGELOG.md)

<details>
<summary>打包与进阶运维说明</summary>

- Python 安装包包含 API、仪表盘和 `/contracts/*`。Node.js 采集器需单独安装。
- 从源码目录验证 Python wheel / sdist 时，使用 `npm run check:py-install-smoke`。只安装 Python 包时，诊断入口是 `/healthz` 与 `/api/v1/status`。
- `npm run check:release:prep` 执行稳定版发布前检查，`npm run bundle:stable` 只刷新带版本号的稳定版适配器包。完整发布还需要重新生成 manifest / checksum 并运行 `npm run check:release-assets:stable`。`npm run check:release:prep:full` 会把实验适配器 一起纳入。
- 发布资产的 manifest / checksum 文件名分别是 `clipulse-stable-release-<version>.manifest.json` 与 `clipulse-stable-release-<version>-sha256.txt`。
- 如果只想公开只读能力，发布 `/api/v1/badges/*` 和 `/api/v1/public/readme/*`，然后设置 `CLIPULSE_ENABLE_PUBLIC_READS=1` 与 `CLIPULSE_PUBLIC_BASE_URL`。
- 只有当 公开入口 位于独立来源 或代理路径，才额外设置 `CLIPULSE_PUBLIC_PROBE_URL`，让 `npm run smoke:deployment` 直接探测它。
- 如果你想验证 公开访问异常时的表现，可以用 `CLIPULSE_EXPECT_PUBLIC_READS_MODE=disabled` 或 `CLIPULSE_EXPECT_PUBLIC_READS_MODE=misconfigured` 运行 `npm run smoke:deployment`。`misconfigured` 用来探测“公开入口 只部分可用”的场景，例如 徽章路由仍可读，但 README 片段路由在代理或出口配置上返回 `503`。请勿长期保留这种配置。
- Gemini 示例通过 `packages/adapter-gemini/dist/cli.js` 处理 `SessionStart`、`BeforeTool`、`AfterTool`、`BeforeAgent`、`AfterAgent`、`SessionEnd`。
- `BeforeAgent` 与兼容 alias `UserPromptSubmit` 不应在同一套接线里同时保留。
- `OpenCode` 的 `session.diff` 继续通过 `CLIPULSE_OPENCODE_ENABLE_SESSION_DIFF=1` 显式启用。

</details>

## 支持与安全

- 公开且不敏感的问题，走 [SUPPORT.md](./SUPPORT.md) 里的路径。
- 漏洞、隐私泄露和任何需要私密处理的报告，走 [SECURITY.md](./SECURITY.md)。
- 公开 bug 或文档缺口，使用 [issue chooser](https://github.com/Boulea7/Clipulse/issues/new/choose)。
