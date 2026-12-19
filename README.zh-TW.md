# Clipulse

[简体中文](./README.md) · 繁體中文 · [English](./README.en.md) · [日本語](./README.ja.md) · [Русский](./README.ru.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [한국어](./README.ko.md)

[![Beta Checks](https://github.com/Boulea7/Clipulse/actions/workflows/beta-checks.yml/badge.svg)](https://github.com/Boulea7/Clipulse/actions/workflows/beta-checks.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-0f766e.svg)](./LICENSE)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-1d4ed8.svg)](./pyproject.toml)
[![Node 22.12+](https://img.shields.io/badge/node-22.12%2B-111827.svg)](./package.json)

Clipulse 將程式設計助手的掛鉤與外掛事件彙整到自行架設的 SQLite 資料庫。你可以在儀表板查看工作與等待時間、檔案變更、語言和模型分布，也可以只公開 README 徽章。

| 支援等級 | 工具 | 設定範例 |
| --- | --- | --- |
| 當前一等支援 | [`Claude Code`](./packages/adapter-claude/README.md) · [`Codex`](./packages/adapter-codex/README.md) | [Claude](./packages/adapter-claude/hooks/hooks.json) · [Codex](./packages/adapter-codex/examples/hooks.json) |
| 實驗性支援 | [`Gemini CLI`](./packages/adapter-gemini/README.md) · [`OpenCode`](./packages/adapter-opencode/README.md) | [Gemini](./packages/adapter-gemini/examples/.gemini/settings.json) · [OpenCode](./packages/adapter-opencode/examples/clipulse.ts) |

預設會傳送專案根目錄的雜湊識別碼、工具與模型名稱、時間戳記及統計數字。原始本機路徑、原始碼、提示詞與完整對話都留在本機。

## 在本機記錄第一次工作階段

在儲存庫根目錄開啟兩個終端機。需要 Node.js 22.12+、npm 10+、Python 3.12+ 和 uv。

<details>
<summary>請程式設計助手協助安裝</summary>

> 閱讀 README.zh-TW.md 和 docs/self-hosting-and-integration.md，依快速開始在本機安裝，執行資料庫移轉並驗證範例工作階段。 變更環境或啟動服務前請先確認。只回報隱去密鑰的指令、待替換變數和驗證結果，不要建立發行版本或標籤。

</details>

在終端機 A 建置穩定版介接程式並啟動 API。請先將下方三個預留值換成不同的隨機密鑰。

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

在終端機 B 使用與 A 相同的 API 權杖。健康檢查應回傳 204。以下指令只在記憶體中將範例改為目前的目錄與時間。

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

開啟[本機儀表板](http://127.0.0.1:8000/)，用 `CLIPULSE_DASHBOARD_TOKEN` 登入，確認看得到 Codex 工作階段。單一啟動事件可能還沒有累計時間。若要持續收集事件，請依上表設定工具。

## 檢查傳送狀態與查閱報表

`/healthz` 只表示服務仍在執行。若找不到工作階段，請用 `/api/v1/status` 檢查設定，再從終端機 B 檢查收集器和待傳送佇列。報表直接讀取同一個 SQLite 資料庫。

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

`sources status` 只檢查目錄與檔案數量，不讀取對話內容。舊事件即使沒有用量或費用，仍可統計時間。[報表與 PWA](./docs/usage-reports-pwa-menubar.md)說明選用欄位和離線快取。離線只快取靜態介面。[macOS 選單列應用程式](./docs/menubar-macos-p0.md)預設只連線至本機，尚未輪詢的配額風險顯示為 `unknown`。

診斷儀表板相容性時請核對 [`/contracts/dashboard-compat.v1.json`](./contracts/dashboard-compat.v1.json)。 執行 `npm run smoke:stable` 檢查穩定版。實驗性介接程式需要先執行 `npm run build`，再執行 `npm run smoke:experimental`。

<details>
<summary>建置並檢查發行檔案</summary>

```bash
npm run check:py-build
npm run check:package:stable
node scripts/release-assets.mjs manifest
node scripts/release-assets.mjs checksums
npm run check:release-assets:stable
```

</details>

## 輸出範例

當你設定了 `CLIPULSE_ENABLE_PUBLIC_READS=1` 和 `CLIPULSE_PUBLIC_BASE_URL` 之後，`/api/v1/public/readme/top-language` 會回傳一段可以直接貼到其他專案 README 的 Markdown。

```md
![Clipulse Top Language](https://clipulse.example/api/v1/badges/top-language.svg)
```

同一組公開路由也提供 `today-time` 和 `this-week-time`。

## 文件入口

[部署與整合](./docs/self-hosting-and-integration.md) · [架構](./docs/architecture.md) · [發行與封裝](./docs/release-and-packaging.md) · [Python 套件](./README.package.md) · [貢獻指南](./CONTRIBUTING.md) · [更新紀錄](./CHANGELOG.md)

<details>
<summary>封裝與維運說明</summary>

- Python 套件包含 API、儀表板和 `/contracts/*`。Node.js 收集器需另行安裝。
- `npm run check:release:prep` 會執行穩定版發行前檢查。若要一併檢查實驗性介接程式，請用 `npm run check:release:prep:full`。
- 若只想分享徽章與 README 片段，只需公開 `/api/v1/badges/*` 和 `/api/v1/public/readme/*`。若公開端點使用不同的來源或代理路徑，再設定 `CLIPULSE_PUBLIC_PROBE_URL`，以 `npm run smoke:deployment` 檢查。
- Gemini 的範例會在 `SessionStart`、`BeforeTool`、`AfterTool`、`BeforeAgent`、`AfterAgent`、`SessionEnd` 呼叫 `packages/adapter-gemini/dist/cli.js`。
- `BeforeAgent` 與相容 alias `UserPromptSubmit` 不應在同一套接線裡同時保留。
- OpenCode 的 `session.diff` 需要設定 `CLIPULSE_OPENCODE_ENABLE_SESSION_DIFF=1` 才會啟用。

</details>

## 支援與安全

一般問題請參閱 [SUPPORT.md](./SUPPORT.md)。程式錯誤或文件疏漏可透過 [GitHub Issues](https://github.com/Boulea7/Clipulse/issues/new/choose) 回報。安全漏洞或隱私外洩請依 [SECURITY.md](./SECURITY.md) 的指示私下通報。
