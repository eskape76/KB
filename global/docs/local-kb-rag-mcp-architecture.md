---
title: Локальная база знаний (RAG + PostgreSQL + MCP + Веб-чат) — архитектура решения
tags:
- rag
- mcp
- postgresql
- pgvector
- ollama
- kb-mcp
- архитектура
visibility: private
---

# Локальная база знаний (RAG + PostgreSQL + MCP + Веб-чат) — архитектура решения

## Назначение и главный принцип

Локальная база знаний (**собственный RAG**) предназначена для хранения, гибридного поиска и локального чат-взаимодействия со знаниями без лишнего расхода облачных токенов Cursor и без отправки данных наружу.

**Ключевой архитектурный принцип:**
- **Файлы Markdown на диске (`~/Documents/KB/`) = единственный источник истины** (удобно хранить под Git, делать бэкапы и править руками).
- **PostgreSQL = одноразовый восстанавливаемый индекс.** Потеря БД не фатальна — весь индекс пересобирается с нуля из файлов на диске командой `reindex`.
- При обращении из Cursor модель получает не целые `.md`-файлы, а только **3–6 релевантных смысловых чанков**, что экономит в среднем **75–90% входных токенов**.

## Файловое пространство (`~/Documents/KB/`)

```text
~/Documents/KB/
├── kb_settings.yaml        # Источник истины настроек (синхронизируется в таблицу kb_settings)
├── global/                 # Глобальные знания (scope='global', project=NULL), любая вложенность подпапок
│   └── docs/
├── projects/               # Проектные знания (scope='project', project='<Имя>'), любая вложенность
│   └── <ИмяПроекта>/
└── _archive/               # Мягкое удаление: сюда переносятся файлы при kb_delete (без удаления с диска)
```

- Подпапки внутри `global/` и `projects/<Имя>/` могут быть произвольной глубины — имена подпапок автоматически добавляются как теги.
- YAML frontmatter в `.md` необязателен (`title`, `tags`, `visibility: private | shared`). Без шапки заголовок берётся из первого `# H1` или имени файла.
- В БД хранятся только **относительные пути** (`global/docs/...`), чтобы при переносе на Linux-сервер/VPS схема работала без правок.

## Стек и компоненты

| Компонент | Реализация | Расположение / Адрес |
|---|---|---|
| СУБД | PostgreSQL 18.7 (Homebrew `postgresql@18`, `brew services`) | `127.0.0.1:5432`, БД `kb` |
| Расширения Postgres | `pg_trgm 1.6` (триграммы), `vector 1.0.0` (`pgvector`, HNSW) | БД `kb` |
| Векторизация (embeddings) | Ollama, модель `bge-m3` (1024 dim, `keep_alive: 30m`) | `http://127.0.0.1:11434` |
| Локальный чат (веб-UI) | Ollama (`qwen3:32b`, `qwen3-coder:30b` MoE и др.) | `http://127.0.0.1:11434` |
| MCP + Web UI демон | Python 3.15, `mcp 2.x` (`MCPServer`), `uvicorn`, `psycopg_pool`, `watchdog`, `httpx` | `/Users/eskape/Documents/Cursor/kb-mcp/` |
| Автозапуск демона | macOS `launchd` (`RunAtLoad`, `KeepAlive`) | `~/Library/LaunchAgents/local.kb-mcp.plist` |
| Логи демона | Файлы stdout / stderr | `~/Library/Logs/kb-mcp/{stdout,stderr}.log` |
| Регистрация в Cursor | Ключ `"kb"` (namespace `user-kb`) | `~/.cursor/mcp.json` |

## Адреса входа (Endpoints)

Сервер слушает строго локальный интерфейс **`127.0.0.1:38475`** (в сеть наружу не открыт):

- **`http://127.0.0.1:38475/mcp`** — точка входа MCP (протокол Streamable HTTP, `stateless_http=True`), обслуживает параллельно все окна Cursor и субагентов через пул соединений `psycopg_pool` (2–10 подключений).
- **`http://127.0.0.1:38475/ui`** (и `/`) — веб-интерфейс (3 вкладки: **Чат по БЗ**, **Статистика и логи**, **Настройки**).
- **`http://127.0.0.1:38475/health`** — статус сервиса и прогресс векторизации чанков.
- Внутренние REST-эндпоинты веб-интерфейса:
  - `POST /api/chat` — SSE-стриминг локального чата Ollama по гибридной выборке из БЗ;
  - `GET /api/models` — список доступных чат-моделей Ollama (embedding-модели скрыты);
  - `GET /api/stats` — сводка документов, чанков, векторизации и экономии токенов (с разбивкой `MCP` vs `Веб-чат`);
  - `GET /api/logs` — серверная пагинация логов (`table`, `source`, `page`, `page_size`);
  - `GET/POST /api/settings` — чтение и атомарное сохранение `kb_settings.yaml` с синхронизацией в PostgreSQL;
  - `POST /api/reindex`, `POST /api/rotate_logs` — ручная переиндексация и ротация логов.

## Схема базы данных PostgreSQL (`kb`)

1. **`kb_settings`** — зеркало файла `kb_settings.yaml` (`key`, `value::jsonb`, `updated_at`).
2. **`kb_documents`** — реестр файлов (`rel_path`, `scope`, `project`, `visibility`, `title`, `tags[]`, `file_sha256`, `file_size_bytes`, `full_tokens_est`, `file_mtime`).
3. **`kb_chunks`** — смысловые чанки (нарезка по `#..####` без разрыва блоков кода и таблиц):
   - `tsv_ru` (`tsvector('russian', ...)` с весом `A` на `heading_path` и `B` на `content`) — GIN-индекс;
   - `tsv_simple` (`tsvector('simple', ...)`) — GIN-индекс для идентификаторов 1С, CLI и латиницы;
   - `gin_trgm_ops` по `content` и `heading_path` — поиск подстрок и опечаток;
   - `embedding vector(1024)` + HNSW-индекс `vector_cosine_ops` (`bge-m3`).
4. **`kb_indexer_logs`** — логи Python-индексатора (`trigger`, `action`, `rel_path`, `chunks_count`, `duration_ms`, `error_message`).
5. **`kb_vector_logs`** — логи обращений к Ollama при построении векторов (`purpose: index | query`, `model`, `input_chars`, `vector_dim`, `duration_ms`, `status`).
6. **`kb_query_logs`** — логи поисковых/читающих запросов и экономии токенов (`source: mcp | web_ui`, `tool`, `query`, `search_mode`, `returned_tokens_est`, `full_docs_tokens_est`, `saved_tokens_est`).

## Гибридный поиск и фоновые процессы

**Как работает поиск (`kb_search` и `/api/chat`):**
1. Полнотекст PostgreSQL (`tsv_ru` + `tsv_simple`): сначала строгий `AND` (`websearch_to_tsquery`), а при длинных разговорных вопросах (когда `AND` дал мало совпадений) — автоматический ранжированный `OR`-фолбэк.
2. Триграммы `pg_trgm` (`word_similarity`) — ловит коды задач, имена модулей 1С, опечатки.
3. Векторный поиск `pgvector` (косинусная близость с `bge-m3`) — если Ollama недоступна, мягко и без ошибок откатывается в `fts_only`.
4. Объединение рангов через **Reciprocal Rank Fusion (RRF)** с приоритетом +15% для текущего `project` в режиме `scope="auto"`.

**Фоновые циклы внутри одного процесса демона:**
- **`watchdog`** — отслеживает изменения `.md` и `kb_settings.yaml` в `~/Documents/KB/` (с debounce 1,5 с и быстрым пропуском неизменённых файлов по `sha256`; неизменённые чанки сохраняют старые векторы).
- **Воркер векторизации Ollama** — фоново выбирает чанки с `embedding IS NULL` батчами и дописывает векторы `bge-m3` (~22 мс на чанк после прогрева на Apple M5 Max).
- **Крон ротации логов** — запускается на старте и каждые `logs.rotation_interval_hours` (6 ч), удаляя записи старше `logs.retention_days` (**10 суток**) во всех трёх таблицах логов (`kb_indexer_logs`, `kb_vector_logs`, `kb_query_logs`).

## Инструменты MCP (`user-kb`)

1. **`kb_search(query, project?, scope="auto", tags?, limit=5)`** — гибридный поиск смысловых чанков (`auto` = `global` + `project`).
2. **`kb_read(doc_id?, rel_path?, section?, chunk_id?, neighbors=1)`** — чтение раздела документа или соседних чанков вокруг найденного.
3. **`kb_save(...)`** — создание, дополнение и точечное редактирование статей (`create`, `update`, `append_section`, `replace_section`, `replace_block`) по `rel_path` или `scope + slug`. Работает через единый `asyncio.Lock` (сериализация записи и Git без `.git/index.lock`), при `confirmed=false` для `global` возвращает `unified diff`, при сохранении делает страховочный снимок (если файл правили руками) + коммит правки в локальный Git и мгновенную FTS-индексацию.
4. **`kb_delete(doc_id?, rel_path?, confirmed)`** — мягкое удаление со страховочным коммитом, переносом в `_archive/<timestamp>/...` и коммитом архивации.
5. **`kb_status(action="stats"|"recent_logs"|"reindex"|"rotate_logs")`** — статистика, последние логи, переиндексация, принудительная ротация.

## Веб-интерфейс и локальные модели (Apple M5 Max, 64 ГБ)

- **Вкладка «Чат по БЗ»:** семантический поиск по всей БЗ без ручных фильтров + стриминг из локальной Ollama с раскрываемыми источниками-чанками. По умолчанию эффект «печатной машинки» выключен (`ui.typewriter_streaming: false`) — ответ выводится целиком после генерации.
- **Вкладка «Статистика и логи»:** разбивка использования и экономии **MCP vs Веб-чат**, фильтры источника (`Все` / `Только MCP` / `Только Веб-чат`), серверная пагинация (`25 / 50 / 100`), опциональное автообновление (5 с).
- **Вкладка «Настройки»:** редактирование всех параметров с атомарной записью в `kb_settings.yaml` и синхронизацией в PostgreSQL.
- **Замер скорости локальных моделей на M5 Max:**
  - `qwen3:32b` (плотная 32.8B) — **~13,6 ток/с**;
  - `qwen3-coder:30b` (MoE 30B / 3B активных) — **~120,2 ток/с** (почти в 9× быстрее).

## Эксплуатация и команды

```bash
# Статус и перезапуск демона
launchctl print "gui/$(id -u)/local.kb-mcp"
launchctl bootout "gui/$(id -u)/local.kb-mcp" && sleep 2 && launchctl bootstrap "gui/$(id -u)" ~/Library/LaunchAgents/local.kb-mcp.plist

# Проверка здоровья и логов демона
curl -s http://127.0.0.1:38475/health
tail -n 50 ~/Library/Logs/kb-mcp/stderr.log

# Подключение к PostgreSQL 18
/opt/homebrew/opt/postgresql@18/bin/psql -d kb
```

## Планы развития (на вырост)

- Кнопка **«Приложить файл»** в веб-чате с диалогом уточнения проекта/брифа и сохранением через `kb_save`.
- Подключение вложений (PDF/картинки в `assets/` + OCR/vision).
- Отдельный индексный слой под **Синтаксис-помощник 1С 8.3.27** и **выгрузки конфигураций 1С** (нарезка `.bsl` по процедурам + резюме через `qwen3-coder`).
- При необходимости — публикация онлайн на VPS (синхронизация `~/Documents/KB` через приватный Git + HTTPS + `Bearer`-токен, фильтрация по `visibility = 'shared'`).
