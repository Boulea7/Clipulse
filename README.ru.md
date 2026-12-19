# Clipulse

[简体中文](./README.md) · [繁體中文](./README.zh-TW.md) · [English](./README.en.md) · [日本語](./README.ja.md) · Русский · [Español](./README.es.md) · [Français](./README.fr.md) · [한국어](./README.ko.md)

[![Beta Checks](https://github.com/Boulea7/Clipulse/actions/workflows/beta-checks.yml/badge.svg)](https://github.com/Boulea7/Clipulse/actions/workflows/beta-checks.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-0f766e.svg)](./LICENSE)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-1d4ed8.svg)](./pyproject.toml)
[![Node 22.12+](https://img.shields.io/badge/node-22.12%2B-111827.svg)](./package.json)

Clipulse собирает события от хуков и плагинов ИИ-ассистентов и хранит их в вашей базе SQLite. На панели видны время работы и ожидания, изменения файлов, распределение по языкам и моделям. Можно опубликовать значок в README и оставить панель закрытой.

| Поддержка | Инструменты | Примеры настройки |
| --- | --- | --- |
| Стабильная | [`Claude Code`](./packages/adapter-claude/README.md) · [`Codex`](./packages/adapter-codex/README.md) | [Claude](./packages/adapter-claude/hooks/hooks.json) · [Codex](./packages/adapter-codex/examples/hooks.json) |
| Экспериментальная | [`Gemini CLI`](./packages/adapter-gemini/README.md) · [`OpenCode`](./packages/adapter-opencode/README.md) | [Gemini](./packages/adapter-gemini/examples/.gemini/settings.json) · [OpenCode](./packages/adapter-opencode/examples/clipulse.ts) |

По умолчанию передаются хеш пути к корню проекта, названия инструментов и моделей, отметки времени и сводные показатели. Исходные пути, код, запросы и стенограммы остаются на вашем компьютере.

## Как записать первый сеанс

Откройте два терминала в корне репозитория. Понадобятся Node.js 22.12 или новее, npm 10 или новее, Python 3.12 или новее и uv.

<details>
<summary>Установка с помощью ИИ-ассистента</summary>

> Прочитай README.ru.md и docs/self-hosting-and-integration.md. Установи Clipulse локально, выполни миграцию и проверь тестовый сеанс. Запроси подтверждение перед изменением окружения и запуском служб. Покажи команды без секретов, переменные для замены и результаты. Не создавай теги и выпуски.

</details>

В терминале A соберите стабильные адаптеры и запустите API. Сначала замените три заглушки разными случайными секретными значениями.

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

В терминале B укажите тот же токен API, что и в A. Проверка доступности должна вернуть 204. Команда подставляет текущий каталог и время в тестовое событие в памяти, сохраняя файл без изменений.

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

Откройте [локальную панель](http://127.0.0.1:8000/), войдите с помощью `CLIPULSE_DASHBOARD_TOKEN` и найдите сеанс Codex. После одного события запуска длительность может быть нулевой. Для постоянного сбора событий настройте инструмент по примеру из таблицы.

## Проверка доставки и отчёты

`/healthz` проверяет только доступность процесса. Если сеанс не появился, проверьте настройки в `/api/v1/status`, затем состояние сборщика и очередь в терминале B. Отчёты читают данные напрямую из той же базы SQLite.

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

`sources status` проверяет наличие каталогов и подсчитывает файлы без чтения переписки. События без данных о токенах и стоимости учитываются в отчётах о времени. [Руководство по отчётам и PWA](./docs/usage-reports-pwa-menubar.md) описывает необязательные поля и кеширование. Для автономной работы сохраняется только статическая оболочка. [Приложение для строки меню macOS](./docs/menubar-macos-p0.md) по умолчанию подключается только к локальному серверу. Пока опрос поставщиков не реализован, риск исчерпания квоты отображается как `unknown`.

<details>
<summary>Сборка и проверка файлов выпуска</summary>

```bash
npm run check:py-build
npm run check:package:stable
node scripts/release-assets.mjs manifest
node scripts/release-assets.mjs checksums
npm run check:release-assets:stable
```

</details>

## Публичные значки

Чтобы поделиться статистикой, задайте `CLIPULSE_ENABLE_PUBLIC_READS=1` и `CLIPULSE_PUBLIC_BASE_URL`. Откройте извне только `/api/v1/badges/*` и `/api/v1/public/readme/*`. По адресу `/api/v1/public/readme/top-language` вы получите Markdown для README. Ещё два варианта — `today-time` и `this-week-time`.

```md
![Clipulse Top Language](https://clipulse.example/api/v1/badges/top-language.svg)
```

Если публичные маршруты обслуживаются на другом домене или по отдельному пути прокси, укажите `CLIPULSE_PUBLIC_PROBE_URL` для проверки через `npm run smoke:deployment`.

## Диагностика и подключение

- В [руководстве по развёртыванию](./docs/self-hosting-and-integration.md) описаны авторизация и обратный прокси. Совместимость панели можно проверить по `/contracts/dashboard-compat.v1.json`.
- `npm run smoke:stable` проверяет стабильные интеграции. Для экспериментальных адаптеров сначала выполните `npm run build`, затем `npm run smoke:experimental`.
- Для Gemini CLI используйте `packages/adapter-gemini/dist/cli.js` и события `SessionStart`, `BeforeTool`, `AfterTool`, `BeforeAgent`, `AfterAgent`, `SessionEnd`.
- Не подключайте одновременно `BeforeAgent` и его псевдоним `UserPromptSubmit`.
- В OpenCode для обработки `session.diff` нужно явно задать `CLIPULSE_OPENCODE_ENABLE_SESSION_DIFF=1`.

## Документация и помощь

- [Архитектура](./docs/architecture.md) и [подготовка выпуска](./docs/release-and-packaging.md). [Пакет Python](./README.package.md) включает API, панель и контракты, а сборщик Node.js устанавливается отдельно.
- [Участие в разработке](./CONTRIBUTING.md) и [история изменений](./CHANGELOG.md).
- [Поддержка](./SUPPORT.md) и [публичные обращения](https://github.com/Boulea7/Clipulse/issues/new/choose). Об уязвимостях и утечках сообщайте конфиденциально по [инструкции](./SECURITY.md).
