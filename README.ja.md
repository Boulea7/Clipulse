# Clipulse

[简体中文](./README.md) · [繁體中文](./README.zh-TW.md) · [English](./README.en.md) · 日本語 · [Русский](./README.ru.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [한국어](./README.ko.md)

[![Beta Checks](https://github.com/Boulea7/Clipulse/actions/workflows/beta-checks.yml/badge.svg)](https://github.com/Boulea7/Clipulse/actions/workflows/beta-checks.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-0f766e.svg)](./LICENSE)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-1d4ed8.svg)](./pyproject.toml)
[![Node 22.12+](https://img.shields.io/badge/node-22.12%2B-111827.svg)](./package.json)

Clipulse はコーディングエージェントのフックやプラグインからイベントを受け取り、自分で管理する SQLite データベースに保存します。ダッシュボードで作業時間、待ち時間、ファイルの変更、言語やモデルの内訳を確認できます。README のバッジだけを公開することもできます。

| 対応状況 | ツール | 設定例 |
| --- | --- | --- |
| 現在の一級対応 | [`Claude Code`](./packages/adapter-claude/README.md) · [`Codex`](./packages/adapter-codex/README.md) | [Claude](./packages/adapter-claude/hooks/hooks.json) · [Codex](./packages/adapter-codex/examples/hooks.json) |
| 実験的な対応 | [`Gemini CLI`](./packages/adapter-gemini/README.md) · [`OpenCode`](./packages/adapter-opencode/README.md) | [Gemini](./packages/adapter-gemini/examples/.gemini/settings.json) · [OpenCode](./packages/adapter-opencode/examples/clipulse.ts) |

既定で送信するのはプロジェクトのルートパスのハッシュ値、ツール名、モデル名、時刻、集計値です。元のパス、ソースコード、プロンプト、会話の全文は端末に残ります。

## ローカルで最初のセッションを記録する

リポジトリのルートでターミナルを 2 つ開きます。Node.js 22.12 以上、npm 10 以上、Python 3.12 以上、uv が必要です。

<details>
<summary>コーディングエージェントにインストールを依頼する</summary>

> README.ja.md と docs/self-hosting-and-integration.md を読み、ローカル環境への導入、データベースの移行、サンプルセッションの確認を行ってください。 環境の変更やサービスの起動前に確認を取り、秘密値を伏せたコマンド、要変更の変数、検証結果を報告してください。タグやリリースは作成しないでください。

</details>

ターミナル A で安定版のアダプターをビルドし、API を起動します。実行前に 3 つの仮の値をそれぞれ異なるランダムな秘密値に置き換えてください。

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

ターミナル B では A と同じ API トークンを使います。ヘルスチェックの応答は 204 です。以下の例では、メモリ上でのみサンプルの作業ディレクトリと時刻を現在の値に更新します。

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

[ローカルのダッシュボード](http://127.0.0.1:8000/)に `CLIPULSE_DASHBOARD_TOKEN` でログインし、Codex のセッションが表示されることを確認します。開始イベントだけでは経過時間がゼロの場合があります。継続して記録するには、上の表を参考にツールを設定してください。

## 送信状況とレポートを確認する

`/healthz` は死活監視用です。セッションが見つからない場合は `/api/v1/status` で実行時の設定を確認し、ターミナル B で収集プログラムと送信待ちのキューを調べます。レポートは同じ SQLite データベースを直接読み込みます。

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

`sources status` はディレクトリの有無とファイル数を調べます。会話の内容は読みません。トークン数や費用がないイベントも時間集計の対象です。[レポートと PWA](./docs/usage-reports-pwa-menubar.md) では省略可能な項目とキャッシュについて説明しています。オフライン用に保存するのは静的な画面だけです。[macOS メニューバーアプリ](./docs/menubar-macos-p0.md)の既定の接続先はループバックのみで、利用枠の監視が未実装のためリスクは `unknown` と表示されます。

ダッシュボードの互換性を診断するときは [`/contracts/dashboard-compat.v1.json`](./contracts/dashboard-compat.v1.json) を参照してください。 安定版は `npm run smoke:stable` で確認します。実験版は `npm run build` の後に `npm run smoke:experimental` を実行します。

<details>
<summary>配布ファイルの作成と検証</summary>

```bash
npm run check:py-build
npm run check:package:stable
node scripts/release-assets.mjs manifest
node scripts/release-assets.mjs checksums
npm run check:release-assets:stable
```

</details>

## 出力例

`CLIPULSE_ENABLE_PUBLIC_READS=1` と `CLIPULSE_PUBLIC_BASE_URL` を設定すると、`/api/v1/public/readme/top-language` は他の README にそのまま貼れる markdown を返します。

```md
![Clipulse Top Language](https://clipulse.example/api/v1/badges/top-language.svg)
```

同じ形式で `today-time` と `this-week-time` も使えます。

## ドキュメント案内

[導入と連携](./docs/self-hosting-and-integration.md) · [アーキテクチャ](./docs/architecture.md) · [リリースとパッケージ作成](./docs/release-and-packaging.md) · [Python パッケージ](./README.package.md) · [開発への参加](./CONTRIBUTING.md) · [変更履歴](./CHANGELOG.md)

<details>
<summary>パッケージと運用上の注意</summary>

- Python パッケージには API、ダッシュボード、`/contracts/*` が含まれます。Node.js の収集ツールは別途導入してください。
- `npm run check:release:prep` で安定版のリリース前チェックを実行できます。実験版も含める場合は `npm run check:release:prep:full` を使います。
- バッジと README 用のコードだけを共有する場合は `/api/v1/badges/*` と `/api/v1/public/readme/*` だけを公開します。公開先のオリジンやプロキシのパスが異なる場合は `CLIPULSE_PUBLIC_PROBE_URL` を設定し、`npm run smoke:deployment` で確認します。
- Gemini の設定例では `packages/adapter-gemini/dist/cli.js` を `SessionStart`、`BeforeTool`、`AfterTool`、`BeforeAgent`、`AfterAgent`、`SessionEnd` から呼び出します。
- `BeforeAgent` と互換 alias `UserPromptSubmit` を同じ導入で同時に配線しないでください。
- OpenCode の `session.diff` は `CLIPULSE_OPENCODE_ENABLE_SESSION_DIFF=1` のときだけ有効です。

</details>

## サポートとセキュリティ

一般的な質問は [SUPPORT.md](./SUPPORT.md) を参照してください。不具合や文書の誤りは [GitHub Issues](https://github.com/Boulea7/Clipulse/issues/new/choose) へ、脆弱性や情報漏えいは [SECURITY.md](./SECURITY.md) の手順で非公開でお知らせください。
