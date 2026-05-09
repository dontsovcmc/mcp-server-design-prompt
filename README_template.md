<!-- mcp-name: io.github.dontsovcmc/<SERVER_NAME> -->

# mcp-server-<SERVER_NAME>

[![Version](https://img.shields.io/badge/version-X.Y.Z-blue)](https://github.com/dontsovcmc/mcp-server-<SERVER_NAME>)

MCP-сервер, CLI-утилита и библиотека Pydantic-моделей для [<API_TITLE>](<API_DOCS_URL>).

- **MCP-сервер** — интеграция с Claude Code, Claude Desktop и другими MCP-клиентами
- **CLI-утилита** — работа с API из терминала, скрипты и автоматизация
- **Pydantic-модели** — типизированные модели API для использования в своих Python-программах

Все данные остаются на вашем компьютере — токен никуда не передаётся.

## Оглавление

- [Возможности](#возможности)
- [MCP-сервер](#mcp-сервер)
  - [Установка](#установка)
  - [Подключение к Claude Code](#подключение-к-claude-code)
  - [Подключение к Claude Desktop](#подключение-к-claude-desktop)
  - [Подключение через --mcp-config](#подключение-через---mcp-config)
  - [Примеры](#примеры-mcp)
- [CLI-утилита](#cli-утилита)
  - [Установка](#установка-cli)
  - [Использование](#использование-cli)
  - [Примеры команд](#примеры-команд)
- [Pydantic-модели](#pydantic-модели)
  - [Установка](#установка-библиотеки)
  - [Использование в своих программах](#использование-в-своих-программах)
- [Переменные окружения](#переменные-окружения)
- [Разработка](#разработка)
- [Лицензия](#лицензия)

## Возможности

<!-- Для серверов с <30 инструментами — перечислить все в таблицах по разделам.
     Для серверов с 30+ инструментами (search+execute) — таблица доменов со ссылками на docs/*.md -->

### <Раздел 1>
| Инструмент | CLI | Описание |
|------------|-----|----------|
| `<server>_tool_name` | `tool-name` | Описание инструмента |

<!-- Если используется паттерн search+execute:

## Архитектура

Сервер использует паттерн **search + execute** — вместо N отдельных инструментов предоставляет 3:

| Инструмент | Описание |
|------------|----------|
| `<prefix>_search` | Поиск действий по описанию на естественном языке |
| `<prefix>_execute` | Выполнение действия по ID |
| `<prefix>_execute_file` | Выполнение действия со скачиванием файла |

### Как это работает

```
LLM: <prefix>_search("cancel order")
→ [{"id": "order-cancel", "params_schema": {"order_id": "int"}, ...}]

LLM: <prefix>_execute("order-cancel", '{"order_id": 12345}')
→ {"status": "ok"}
```

### Доступные действия (N)

| Домен | Кол-во | Описание |
|-------|--------|----------|
| [`domain`](docs/domain.md) | 10 | Описание домена |
-->

---

## MCP-сервер

### Установка

#### Шаг 1. Получить <ТИП_КЛЮЧА>

1. Войдите в [<НАЗВАНИЕ_СЕРВИСА>](<URL_ЛИЧНОГО_КАБИНЕТА>)
2. Перейдите в **Настройки** → **<РАЗДЕЛ>**
3. Создайте ключ / токен
4. Скопируйте

#### Шаг 2. Подключить MCP-сервер

### Подключение к Claude Code

**Способ 1: через uvx** (не требует установки пакета)

> Требуется [uv](https://docs.astral.sh/uv/) — если не установлен:
> ```bash
> curl -LsSf https://astral.sh/uv/install.sh | sh
> ```

```bash
claude mcp add <SERVER_NAME> \
  -e <ENV_TOKEN>=ваш_токен \
  -- uvx mcp-server-<SERVER_NAME>
```

**Способ 2: через pip**

```bash
pip install mcp-server-<SERVER_NAME>

claude mcp add <SERVER_NAME> \
  -e <ENV_TOKEN>=ваш_токен \
  -- python -m mcp_server_<MODULE_NAME>
```

Для удаления:
```bash
claude mcp remove <SERVER_NAME>
```

### Подключение к Claude Desktop

Добавьте в конфигурационный файл:

| Клиент | ОС | Путь к файлу |
|--------|----|-------------|
| Claude Code | все | `~/.claude/settings.json` (секция `mcpServers`) |
| Claude Desktop | macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Claude Desktop | Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| Claude Desktop | Linux | `~/.config/Claude/claude_desktop_config.json` |

**Через uvx:**
```json
{
  "mcpServers": {
    "<SERVER_NAME>": {
      "command": "uvx",
      "args": ["mcp-server-<SERVER_NAME>"],
      "env": {
        "<ENV_TOKEN>": "ваш_токен"
      }
    }
  }
}
```

**Через pip** (после `pip install mcp-server-<SERVER_NAME>`):
```json
{
  "mcpServers": {
    "<SERVER_NAME>": {
      "command": "python",
      "args": ["-m", "mcp_server_<MODULE_NAME>"],
      "env": {
        "<ENV_TOKEN>": "ваш_токен"
      }
    }
  }
}
```

### Подключение через --mcp-config

Подключает сервер только на время одной сессии Claude, не сохраняя в настройки. Токен хранится в отдельном `.env.mcp` файле, а не в конфиге Claude.

Из JSON-строки:
```bash
claude --mcp-config '{"<SERVER_NAME>":{"command":"bash","args":["-c","source ~/.env.mcp && exec uvx mcp-server-<SERVER_NAME>"]}}'
```

Из файла:
```bash
claude --mcp-config ~/mcp-servers.json
```

Пример `~/mcp-servers.json`:
```json
{
  "<SERVER_NAME>": {
    "command": "bash",
    "args": ["-c", "source ~/.env.mcp && exec uvx mcp-server-<SERVER_NAME>"]
  }
}
```

Пример `~/.env.mcp`:
```
<ENV_TOKEN>=ваш_токен
```

#### Шаг 3. Проверить

Попросите Claude: *«<ПРИМЕР_ЗАПРОСА>»* — он вызовет `<TOOL_NAME>`.

### Примеры (MCP)

<!-- Примеры в формате: фраза на естественном языке → какой инструмент вызовет Claude -->

- «<пример запроса 1>» → `<tool_1>`
- «<пример запроса 2>» → `<tool_2>`
- «<пример запроса 3>» → `<tool_3>`

---

## CLI-утилита

### Установка (CLI)

```bash
pip install mcp-server-<SERVER_NAME>
```

Переменная окружения `<ENV_TOKEN>` должна быть установлена:

```bash
export <ENV_TOKEN>=ваш_токен
```

Или через файл:

```bash
mcp-server-<SERVER_NAME> --env /path/to/.env <command>
```

Формат файла — `KEY=VALUE`, по одной переменной на строку, `#`-комментарии.

### Использование (CLI)

Без аргументов запускается MCP-сервер, с командой — CLI. Все команды выводят JSON.

```bash
# Версия
mcp-server-<SERVER_NAME> --version

# Справка
mcp-server-<SERVER_NAME> --help
mcp-server-<SERVER_NAME> <command> --help
```

### Примеры команд

```bash
# <Категория 1>
mcp-server-<SERVER_NAME> <command-1> [аргументы]
mcp-server-<SERVER_NAME> <command-2> [аргументы]

# <Категория 2>
mcp-server-<SERVER_NAME> <command-3> [аргументы]
```

#### Пример вывода

```bash
$ mcp-server-<SERVER_NAME> <command>
{"key": "value", "status": "ok"}
```

---

## Pydantic-модели

Пакет содержит типизированные Pydantic-модели всех объектов API. Модели можно использовать в своих Python-программах для валидации данных и автодополнения в IDE.

### Установка (библиотеки)

```bash
pip install mcp-server-<SERVER_NAME>
```

### Использование в своих программах

```python
from mcp_server_<MODULE_NAME>.models import <ModelName>

# Валидация данных из API
data = {"field1": "value1", "field2": 42}
obj = <ModelName>.model_validate(data)
print(obj.field1)  # type-safe доступ к полям

# Создание объекта
obj = <ModelName>(field1="value1", field2=42)
print(obj.model_dump_json())
```

Все модели используют `extra="allow"` для forward compatibility — неизвестные поля API не вызывают ошибок.

Полный список моделей: [`models.py`](src/mcp_server_<MODULE_NAME>/models.py)

---

## Переменные окружения

| Переменная | Обязательная | По умолчанию | Описание |
|------------|:------------:|:------------:|----------|
| `<ENV_TOKEN>` | да | — | <Описание токена> |
| `<PREFIX>_TIMEOUT` | нет | `30` | Таймаут HTTP-запросов к API (секунды) |
| `<PREFIX>_FILE_TIMEOUT` | нет | `60` | Таймаут скачивания файлов (секунды) |

<!-- Добавить server-specific env vars если есть -->

<!-- Если есть лимиты API:

## Лимиты API

- N запросов/секунду на IP
- N запросов/день на пользователя
-->

## Разработка

```bash
pip install -e ".[test]"
ruff check src/ tests/
pytest tests/ -v
```

## Лицензия

MIT
