# Аудит MCP-серверов — задачи

Аудит проведён 2026-05-10 по шаблонам `development_template.md`, `CLAUDE_template.md`, `README_template.md`.

## Итоговая таблица

| Сервер | README.md | CLAUDE.md | development.md | Итог |
|--------|:---------:|:---------:|:--------------:|:----:|
| cdek | ✅ | ✅ | ✅ | ✅ |
| ozon-seller | ✅ | ✅ | ✅ | ✅ |
| tochka-bank | ✅ | ✅ | ✅ | ✅ |
| wildberries | 🟡 | 🔴 | 🟡 | 🔴 |
| yandex-direct | 🟡 | ✅ | ✅ | 🟡 |
| yandex-market-seller | 🔴 | 🟡 | ✅ | 🔴 |
| yandex-metrika | ✅ | ✅ | ✅ | ✅ |

Эталоны: `ozon-seller/development.md`, `yandex-metrika/README.md`, `tochka-bank/CLAUDE.md`.

---

## 🔴 CRITICAL

### [x] 1. cdek/development.md — добавить все разделы правил кода

Файл содержит только диагностику (4 443 байт вместо ~19 000 в шаблоне).

**Отсутствуют разделы:**
- Безопасность (path validation через `_safe_output_path()`, JSON parsing через `_parse_json()`, secrets, env loading, stdout, HTTP responses без `resp.text`, personal data)
- Обработка ошибок (no silent exceptions, HTTP errors → RuntimeError, validation → ValueError)
- Стиль кода (именование с `_`, типы Python 3.10+, импорты, ruff 120 символов)
- Архитектура (singleton `server._api`, HTTP helpers `_get/_post/_put/_delete/_get_bytes`, таймауты через env, polling backoff, server instructions, env helpers)
- Pydantic-модели (`extra="allow"`, `Field(description=...)`, no PassThroughParams)
- Логирование (`basicConfig` только в `server.py`)
- Тесты (мок на уровне класса, 4 обязательных типа покрытия: happy path / invalid JSON / API error / path traversal)
- Именование (kebab-case CLI, snake_case с префиксом MCP, паритет CLI↔MCP)
- Документация (русский язык, бейджик версии, README в том же PR)
- Публикация (`mcp-publisher validate && python3 -m build && twine upload ...`)

**Действие:** скопировать все недостающие разделы из `development_template.md`, заменив плейсхолдеры: `<name>` → `cdek`, `ApiClass` → `CdekAPI`, `<PREFIX>` → `CDEK`.

---

### [ ] 2. wildberries/CLAUDE.md — исправить 6 отклонений

**2.1. Неверная ссылка на правила (строка 5)**
```diff
- **CRITICAL: Все правила разработки описаны ниже. Всегда следовать им при любых изменениях кода, тестов и документации.**
+ **CRITICAL: Все правила разработки описаны в [development.md](development.md). Всегда следовать им при любых изменениях кода, тестов и документации.**
```

**2.2. Добавить раздел `### Загрузка переменных из файла`** (после `### Запуск из исходников`):
```markdown
### Загрузка переменных из файла

```bash
# MCP-сервер с env-файлом
mcp-server-wildberries --env /path/to/.env

# CLI с env-файлом
mcp-server-wildberries --env /path/to/.env <command>
```

`--env` загружает переменные через `python-dotenv` до инициализации сервера. Без `--env` — стандартные переменные окружения.
```

**2.3. Добавить `ruff check` в тесты**
```diff
 ### Запуск тестов

 ```bash
+ruff check src/ tests/
 pytest tests/ -v
 ```
```

**2.4. Добавить раздел `### README.md`** (после `### Обновление MCP-сервера`):
```markdown
### README.md

При изменениях в коде обновлять [README.md](README.md):
- **Новый инструмент** — добавить строку в таблицу «Возможности» (MCP tool + CLI команда + описание).
- **Новая CLI-команда** — добавить в раздел «CLI-режим» → «Команды».
- **Новая переменная окружения** — добавить в таблицу «Переменные окружения».
- **Новый релиз** — обновить версию в бейджике.
```

**2.5. Добавить раздел `### Публикация версии`** (в конец файла):
```markdown
### Публикация версии

Валидация, сборка, загрузка в PyPI и публикация в MCP Registry — одной командой:

```bash
mcp-publisher validate && python3 -m build && twine upload dist/* && rm -rf ./dist && mcp-publisher login github && mcp-publisher publish
```
```

**2.6. Добавить `server.json` в правило версионирования**
```diff
- **В КАЖДОМ PR** обновлять версию в `pyproject.toml` и `src/mcp_server_wildberries/__init__.py` (patch для фиксов, minor для новых фич).
+ **В КАЖДОМ PR** обновлять версию в `pyproject.toml`, `src/mcp_server_wildberries/__init__.py` и `server.json` (patch для фиксов, minor для новых фич).
```

---

### [ ] 3. yandex-market-seller/README.md — переработать под шаблон

**3.1. Добавить `mcp-name` комментарий** в первую строку:
```markdown
<!-- mcp-name: io.github.dontsovcmc/yandex-market-seller -->
```

**3.2. Исправить описание** на стандартное:
```markdown
MCP-сервер, CLI-утилита и библиотека Pydantic-моделей для [Yandex Market Partner API](...).

- **MCP-сервер** — интеграция с Claude Code, Claude Desktop и другими MCP-клиентами
- **CLI-утилита** — работа с API из терминала, скрипты и автоматизация
- **Pydantic-модели** — типизированные модели API для использования в своих Python-программах

Все данные остаются на вашем компьютере — токен никуда не передаётся.
```

**3.3. Исправить ToC** на стандартный (с разделами MCP-сервер, CLI-утилита, Pydantic-модели, Разработка).

**3.4. Заменить список 131 инструмента на search+execute архитектуру** — по образцу `ozon-seller/README.md`:
- Секция "Архитектура" с таблицей 3 инструментов (`ym_search`, `ym_execute`, `ym_execute_file`)
- Секция "Доступные действия" с таблицей доменов и ссылками на `docs/*.md`
- Создать файлы `docs/orders.md`, `docs/products.md` и т.д.

**3.5. Переименовать `## Настройка` → `## MCP-сервер`**, добавить стандартные подразделы.

**3.6. Добавить раздел `### Подключение через --mcp-config`**.

**3.7. Добавить раздел `## CLI-утилита`** со стандартной структурой (Установка, Использование, Примеры команд).

**3.8. Добавить раздел `## Pydantic-модели`** с установкой и примерами:
```python
from mcp_server_yandex_market_seller.models import SomeModel
obj = SomeModel.model_validate(data)
```

**3.9. Добавить раздел `## Разработка`**:
```bash
pip install -e ".[test]"
ruff check src/ tests/
pytest tests/ -v
```

---

## 🟡 HIGH

### [ ] 4. yandex-market-seller/CLAUDE.md — два исправления

**4.1. Добавить `ruff check` в тесты**
```diff
 ### Запуск тестов

 ```bash
+ruff check src/ tests/
 pytest tests/ -v
 ```
```

**4.2. Добавить `mcp-publisher validate &&` в команду публикации**
```diff
- python3 -m build && twine upload dist/* && rm -rf ./dist && mcp-publisher login github && mcp-publisher publish
+ mcp-publisher validate && python3 -m build && twine upload dist/* && rm -rf ./dist && mcp-publisher login github && mcp-publisher publish
```

---

### [ ] 5. yandex-direct — создать `__main__.py`

Все остальные серверы имеют этот файл. Без него не работает `python -m mcp_server_yandex_direct`.

```python
# src/mcp_server_yandex_direct/__main__.py
from mcp_server_yandex_direct import main

main()
```

Также добавить в CLAUDE.md структуру:
```
├── __main__.py          # python -m entry point
```

---

### [ ] 6. wildberries/development.md — дополнить до полного шаблона

9 998 байт (53% шаблона). Добавить разделы:
- "Как Claude запускает MCP-сервер" (диаграмма stdin/stdout)
- "`✗ Failed to connect` — что делать" (5 шагов)
- "Частые проблемы" (таблица симптом/причина/решение)
- "Публикация версии"

---

### [ ] 7. wildberries/README.md — проверить структуру по шаблону

Файл всего 9 003 байта. Сверить наличие:
- Раздел "Pydantic-модели" с установкой и примером кода
- Раздел "CLI-утилита" со стандартными подразделами
- Полная таблица переменных окружения (включая `WB_TIMEOUT`, `WB_FILE_TIMEOUT`)
- Раздел "Разработка"

---

## 🟢 MEDIUM

### [ ] 8. wildberries — переименовать `_j` → `_to_json`

В `src/mcp_server_wildberries/_shared.py` хелпер `_j` нарушает правило именования из шаблона:
> "Имена должны быть читаемыми: `_to_json`, `_parse_json`, не `_j`, `_p`, `_s`"

Переименовать во всех местах использования (server.py, cli.py и других).
