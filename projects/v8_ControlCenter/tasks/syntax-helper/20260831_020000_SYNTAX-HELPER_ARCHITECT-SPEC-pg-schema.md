# SYNTAX-HELPER — Архитектурная спецификация и ТЗ: Схема PostgreSQL и формат Синтаксис-Помощника 1С

**Jira:** SYNTAX-HELPER  
**Дата:** 31.08.2026  
**Роль:** Архитектор (architect)  
**Статус:** Согласовано к передаче в разработку и администрирование  

---

## 1. Техническое задание (ТЗ)

### 1.1. Назначение
Создание централизованной реляционной базы данных документации Синтаксис-Помощника платформы 1С:Предприятие (начиная с 8.3.27+) в СУБД PostgreSQL на инфраструктуре Ubuntu VM с CLI-интерфейсом быстрого поиска. Решение предназначено для обеспечения агентов Экипажа и разработчиков мгновенным, точным и компактным контекстом по типам, методам, свойствам, конструкторам и глобальному контексту 1С без раздувания git-репозиториев и контекстного окна LLM.

### 1.2. Термины
| Термин | Определение |
|---|---|
| **Синтаксис-Помощник (СП)** | Встроенная справочная система платформы 1С:Предприятие, поставляемая в дистрибутивах в формате `.hbk`. |
| **`.hbk`** | Бинарно-контейнерный формат файлов справки 1С (Help Book), содержащий HTML-страницы, оглавление и метаданные. |
| **Объект синтаксиса (`syntax_object`)** | Тип данных платформы, менеджер, прикладной объект, системное перечисление или раздел глобального контекста. |
| **Член синтаксиса (`syntax_member`)** | Конкретный метод, свойство, конструктор или событие объекта синтаксиса. |
| **Контекст доступности** | Доступность вызова элемента на клиенте, сервере, мобильном клиенте/сервере, внешнем соединении и т.д. |
| **`pg_trgm`** | Расширение PostgreSQL для триграммного нечёткого поиска (Fuzzy search) и расчёта сходства строк (`%`, `<->`). |

### 1.3. Функциональные требования (ФТ)
- **ФТ1 (Мультиверсионность):** Хранение нескольких версий платформы (например, `8.3.24`, `8.3.26`, `8.3.27`) с возможностью указания версии по умолчанию и поиска по конкретной версии.
- **ФТ2 (Иерархическая структура):** Поддержка классификации СП (Глобальный контекст, Прикладные объекты, Универсальные коллекции, Системные перечисления, Диаграммы и т.д.).
- **ФТ3 (Двуязычность):** Полноценное хранение и поиск по русским и английским идентификаторам (например, `Массив` / `Array`, `Добавить` / `Add`).
- **ФТ4 (Точный и нечёткий поиск):** 
  - Точный поиск по полному имени (`Массив.Добавить`, `СправочникМенеджер.НайтиПоРеквизиту`).
  - Быстрый триграммный поиск при опечатках или частичном вводе (`pg_trgm`).
  - Полнотекстовый поиск по содержимому описаний и параметров (`tsvector` на русском и английском).
- **ФТ5 (Контекст доступности и сигнатуры):** Чёткая структуризация контекста выполнения (Тонкий клиент, Сервер, Мобильное приложение и т.д.) и сигнатур вызова с параметрами.
- **ФТ6 (Компактный Markdown):** Хранение нормализованного Markdown-представления для каждой статьи, оптимизированного под промпты LLM.
- **ФТ7 (CLI-интерфейс `1c-help`):** Консольная утилита с выводом в формате Plain Markdown и JSON для интеграции в инструменты агентов.

### 1.4. Нефункциональные требования (НФТ)
- **НФТ1 (Скорость ответа):** Время выполнения запроса поиска по индексу — не более 10 мс.
- **НФТ2 (Экономия токенов LLM):** Карточка статьи метода/свойства в Markdown должна быть очищена от визуального HTML-мусора и содержать только семантику (сигнатура, доступность, параметры, возвращаемое значение, описание, пример).
- **НФТ3 (Изоляция и безопасность):** БД развертывается в выделенной схеме PostgreSQL `syntax_helper` с доступом по выделенному пользователю `v8_docs_user`.

### 1.5. Критерии приёмки
1. Дано: развернутая БД PostgreSQL 16+ на Ubuntu VM со схемой `syntax_helper`. Когда выполняется DDL-скрипт инициализации — тогда создаются все таблицы, внешние ключи, расширение `pg_trgm` и GIN-индексы без ошибок.
2. Дано: загруженные данные платформы 8.3.27. Когда агент выполняет поиск `Массив.Вставить` через CLI или SQL — тогда возвращается структурированная карточка с сигнатурой `Вставить(Индекс, Значение)`, контекстом доступности (Тонкий клиент, веб-клиент, мобильный клиент, сервер, ...) и описанием типов параметров.
3. Дано: запрос с опечаткой `ТаблицЗначений.НайтиСтроки`. Когда работает триграммный поиск — тогда первым результатом возвращается `ТаблицаЗначений.НайтиСтроки`.
4. Дано: экспорт статьи в Markdown. Когда текст передается в LLM — тогда он занимает минимальный объем токенов и содержит всю необходимую синтаксическую информацию.

---

## 2. Архитектурное решение

### 2.1. Контур и потоки данных

```
  [ Дистрибутив 1C (.hbk) ] 
             │
             ▼ (Admin / VM /opt/1cv8)
  [ Парсер hbk_extractor / python-parser ]
             │
             ▼ (JSON / Bulk Copy)
┌─────────────────────────────────────────────────────────────┐
│  PostgreSQL (Ubuntu VM) — DB: v8_docs, Schema: syntax_helper│
│  ├── doc_versions                                           │
│  ├── syntax_categories                                      │
│  ├── syntax_objects                                         │
│  └── syntax_members                                         │
└─────────────────────────────────────────────────────────────┘
             ▲
             │ (libpq / psycopg / asyncpg)
┌─────────────────────────────────────────────────────────────┐
│  CLI Утилита / Инструмент Экипажа (1c-help)                 │
│  ├── 1c-help search "СтроковыеФункции"                      │
│  ├── 1c-help get "Массив.Добавить"                          │
│  └── 1c-help type "Запрос"                                  │
└─────────────────────────────────────────────────────────────┘
```

---

### 2.2. DDL Схема базы данных (PostgreSQL)

```sql
-- Создание расширений
CREATE EXTENSION IF NOT EXISTS "pg_trgm";
CREATE EXTENSION IF NOT EXISTS "btree_gin";

CREATE SCHEMA IF NOT EXISTS syntax_helper;
SET search_path TO syntax_helper, public;

-- 1. Версии документации
CREATE TABLE doc_versions (
    id SERIAL PRIMARY KEY,
    version_string VARCHAR(32) NOT NULL UNIQUE,  -- '8.3.27.1500', '8.3.24'
    major_minor VARCHAR(16) NOT NULL,            -- '8.3.27'
    release_date DATE,
    is_default BOOLEAN DEFAULT FALSE,
    raw_source_path TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    metadata JSONB DEFAULT '{}'::jsonb
);

-- 2. Категории и разделы Синтаксис-Помощника
CREATE TABLE syntax_categories (
    id SERIAL PRIMARY KEY,
    version_id INT NOT NULL REFERENCES doc_versions(id) ON DELETE CASCADE,
    parent_id INT REFERENCES syntax_categories(id) ON DELETE CASCADE,
    code VARCHAR(128) NOT NULL,
    name_ru VARCHAR(256) NOT NULL,
    name_en VARCHAR(256),
    sort_order INT DEFAULT 0,
    CONSTRAINT uq_category_version_code UNIQUE (version_id, code)
);

-- 3. Объекты синтаксиса (Типы, Менеджеры, Глобальный контекст)
CREATE TABLE syntax_objects (
    id SERIAL PRIMARY KEY,
    version_id INT NOT NULL REFERENCES doc_versions(id) ON DELETE CASCADE,
    category_id INT REFERENCES syntax_categories(id) ON DELETE SET NULL,
    name_ru VARCHAR(256) NOT NULL,
    name_en VARCHAR(256),
    object_kind VARCHAR(64) NOT NULL DEFAULT 'Object', -- 'Object', 'GlobalContext', 'Enum', 'Collection', 'Manager'
    summary TEXT,
    description_md TEXT,
    source_url_or_file VARCHAR(512),
    
    -- Полнотекстовый вектор для поиска по описанию типа
    search_vector_ru tsvector GENERATED ALWAYS AS (
        to_tsvector('russian', coalesce(name_ru, '') || ' ' || coalesce(summary, '') || ' ' || coalesce(description_md, ''))
    ) STORED,
    
    CONSTRAINT uq_object_version_name UNIQUE (version_id, name_ru)
);

-- 4. Члены объектов (Методы, Свойства, Конструкторы, События)
CREATE TABLE syntax_members (
    id SERIAL PRIMARY KEY,
    version_id INT NOT NULL REFERENCES doc_versions(id) ON DELETE CASCADE,
    object_id INT REFERENCES syntax_objects(id) ON DELETE CASCADE,
    
    name_ru VARCHAR(256) NOT NULL,
    name_en VARCHAR(256),
    full_name_ru VARCHAR(512) NOT NULL, -- 'Массив.Добавить', 'ГлобальныйКонтекст.Сообщить'
    full_name_en VARCHAR(512),          -- 'Array.Add'
    
    member_kind VARCHAR(32) NOT NULL,   -- 'Method', 'Property', 'Constructor', 'Event'
    
    -- Сигнатура и контекст
    signature_ru TEXT,                  -- 'Добавить(<Значение>)'
    signature_en TEXT,                  -- 'Add(<Value>)'
    return_type VARCHAR(256),           -- 'Число', 'Строка', 'Неопределено', etc.
    
    -- Контекст доступности
    availability TEXT[],                -- ARRAY['Тонкий клиент', 'Сервер', 'Мобильное приложение (клиент)']
    
    summary TEXT,
    content_md TEXT NOT NULL,           -- Нормализованное Markdown-описание
    params_info JSONB DEFAULT '[]'::jsonb, -- Структурированный массив параметров: [{"name": "Значение", "type": "Произвольный", "description": "...", "optional": false}]
    examples_md TEXT,
    
    -- Полнотекстовый вектор
    search_vector_ru tsvector GENERATED ALWAYS AS (
        setweight(to_tsvector('russian', coalesce(full_name_ru, '')), 'A') ||
        setweight(to_tsvector('russian', coalesce(name_ru, '')), 'A') ||
        setweight(to_tsvector('russian', coalesce(summary, '')), 'B') ||
        setweight(to_tsvector('russian', coalesce(content_md, '')), 'C')
    ) STORED,
    
    created_at TIMESTAMPTZ DEFAULT NOW(),
    CONSTRAINT uq_member_version_fullname UNIQUE (version_id, full_name_ru, member_kind)
);

-- 5. Связи между объектами и элементами ("См. также", возвращаемые типы, типы параметров, семейства)
CREATE TABLE syntax_relations (
    id SERIAL PRIMARY KEY,
    version_id INT NOT NULL REFERENCES doc_versions(id) ON DELETE CASCADE,
    
    -- Источник связи (объект или метод/свойство)
    source_object_id INT REFERENCES syntax_objects(id) ON DELETE CASCADE,
    source_member_id INT REFERENCES syntax_members(id) ON DELETE CASCADE,
    
    -- Назначение связи (если удалось сопоставить с объектом/методом в БД)
    target_object_id INT REFERENCES syntax_objects(id) ON DELETE SET NULL,
    target_member_id INT REFERENCES syntax_members(id) ON DELETE SET NULL,
    
    -- Текстовое наименование цели (для внешних ссылок, примитивных типов или нераспознанных узлов)
    target_name_ru VARCHAR(256) NOT NULL,
    relation_kind VARCHAR(32) NOT NULL DEFAULT 'see_also', -- 'see_also', 'returns', 'param_type', 'family'
    
    description VARCHAR(256),
    sort_order INT DEFAULT 0,
    
    CONSTRAINT chk_source_exists CHECK (source_object_id IS NOT NULL OR source_member_id IS NOT NULL)
);

-- Индексы B-Tree
CREATE INDEX idx_syntax_categories_version ON syntax_categories(version_id, parent_id);
CREATE INDEX idx_syntax_objects_lookup ON syntax_objects(version_id, name_ru);
CREATE INDEX idx_syntax_objects_lookup_en ON syntax_objects(version_id, name_en);
CREATE INDEX idx_syntax_members_object ON syntax_members(object_id);
CREATE INDEX idx_syntax_members_lookup ON syntax_members(version_id, full_name_ru);
CREATE INDEX idx_syntax_members_kind ON syntax_members(version_id, member_kind);

-- Индексы связей
CREATE INDEX idx_syntax_relations_src_obj ON syntax_relations(source_object_id, relation_kind);
CREATE INDEX idx_syntax_relations_src_mem ON syntax_relations(source_member_id, relation_kind);
CREATE INDEX idx_syntax_relations_target_obj ON syntax_relations(target_object_id);

-- Индексы Триграмм (Fuzzy search)
CREATE INDEX trgm_idx_syntax_objects_ru ON syntax_objects USING gin (name_ru gin_trgm_ops);
CREATE INDEX trgm_idx_syntax_objects_en ON syntax_objects USING gin (name_en gin_trgm_ops);
CREATE INDEX trgm_idx_syntax_members_ru ON syntax_members USING gin (full_name_ru gin_trgm_ops);
CREATE INDEX trgm_idx_syntax_members_name_ru ON syntax_members USING gin (name_ru gin_trgm_ops);
CREATE INDEX trgm_idx_syntax_members_en ON syntax_members USING gin (full_name_en gin_trgm_ops);

-- Полнотекстовые индексы GIN
CREATE INDEX gin_idx_syntax_objects_search ON syntax_objects USING gin (search_vector_ru);
CREATE INDEX gin_idx_syntax_members_search ON syntax_members USING gin (search_vector_ru);
```

---

### 2.3. Нормализованный формат Markdown для статей (`content_md`)

Для минимального расхода контекста LLM формируется строго типизированный Markdown:

```markdown
### Массив.Вставить / Array.Insert
**Вид:** Метод | **Возвращает:** `Неопределено`  
**Доступность:** Тонкий клиент, веб-клиент, мобильный клиент, сервер, мобильный сервер, внешнее соединение.

#### Синтаксис
`Вставить(<Индекс>, <Значение>)`

#### Параметры
- `<Индекс>` (Число, обязательный): Позиция вставки элемента (нумерация с 0).
- `<Значение>` (Произвольный, обязательный): Значение вставляемого элемента.

#### Описание
Вставляет значение в массив по указанному индексу. Существующие элементы смещаются вправо.

#### Пример
```bsl
Список = Новый Массив;
Список.Добавить("Первый");
Список.Вставить(0, "Нулевой");
```

#### См. также
- `Массив.Добавить`
- `Массив.Удалить`
- `ФиксированныйМассив`
```

---

### 2.4. Спецификация контракта CLI `1c-help`

Консольная утилита `1c-help` (или скрипт `tools/syntax_helper/cli.py`):

1. **Команда `search` (нечёткий и полнотекстовый поиск):**
   ```bash
   1c-help search "ТаблицаЗначений.Сортировать" [--version 8.3.27] [--json]
   ```
   *Вывод:* Список наиболее подходящих членов/объектов с ранжированием соответствия.

2. **Команда `get` (мгновенное извлечение статьи):**
   ```bash
   1c-help get "Массив.Найти" [--version 8.3.27]
   ```
   *Вывод:* Чистый Markdown-блок статьи.

3. **Команда `type` (краткий обзор типа и его методов):**
   ```bash
   1c-help type "Запрос" [--version 8.3.27]
   ```
   *Вывод:* Список всех методов, свойств и конструкторов объекта.

---

## 3. Architecture Decision Records (ADR)

### ADR-1: Выбор PostgreSQL с `pg_trgm` и `tsvector` вместо внешнего движка Elasticsearch/Meilisearch
- **Контекст:** Требуется быстрый поиск по документации 1С для Экипажа на уже существующей VM.
- **Варианты:**
  1. *Отдельный сервис Elastic/Meilisearch:* Плюсы: готовый типографический поиск. Минусы: дополнительное потребление RAM на VM, отдельный процесс/демон, избыточная сложность.
  2. *PostgreSQL (существующая СУБД на VM) + `pg_trgm` + `tsvector`:* Плюсы: нулевой оверхед по новой инфраструктуре, сверхбыстрые индексы GIN/Trigram, поддержка транзакционности версий и связей родитель-потомок.
- **Решение:** Выбран **Вариант 2 (PostgreSQL)**.
- **Последствия:** Инфраструктура остается компактной и легко бэкапится стандартными средствами `pg_dump`.

### ADR-2: Гранулярная реляционная модель (`syntax_objects` + `syntax_members`) с предгенерацией Markdown
- **Контекст:** Как хранить страницы СП: единым «сырым» HTML/текстом или структурированными записями.
- **Варианты:**
  1. *Хранение сырых HTML-файлов в BLOB/JSON:* Плюсы: простой парсер. Минусы: при каждом запросе агента тратится контекст на парсинг HTML; невозможно фильтровать по контексту доступности (Сервер/Клиент).
  2. *Реляционная гранулярность с предгенерацией чистого Markdown и JSON-параметров:* Плюсы: мгновенная отдача готового фрагмента прямо в LLM, возможность делать точные SQL-выборки «все серверные методы объекта Х».
- **Решение:** Выбран **Вариант 2**.
- **Последствия:** Требуется качественный этап трансформации при загрузке новых версий платформы.

---

## 4. Риски и технический долг

| Риск | Влияние | Митигирование |
|---|---|---|
| Изменение формата файлов справки в будущих версиях 1С | Среднее | Изоляция слоя экстрактора (`hbk_extractor`) в виде отдельного модуля. |
| Коллизии одинаковых имен методов в разных типах (например, `Найти`, `Количество`) | Высокое | Все члены адресуются через составной уникальный ключ `(version_id, full_name_ru, member_kind)`. |
| Высокий объем базы данных при добавлении десятков версий | Низкое | Справка одной версии 1С в чистом тексте занимает ~30-50 МБ. 10 версий займут < 1 ГБ RAM/Disk в Postgres. |

---

## 5. План Runbook для Базы Знаний (`knowledgebase/docs/`)

После утверждения и развертывания решения администратором и разработчиком будет подготовлен документ:
- `docs/1c-syntax-helper-postgres-guide.md` — Инструкция по развертыванию, схеме БД, парсингу новых релизов платформы на Ubuntu VM и использованию CLI.
*(Перед сохранением в knowledgebase будет запрошено дословное подтверждение владельца).*

---

## 6. Передача в разработку и эксплуатацию

- **Администратору (`admin`):**
  - Создать БД `v8_docs`, схему `syntax_helper` и пользователя `v8_docs_user` на Ubuntu VM.
  - Найти расположение файлов `.hbk` в `/opt/1cv8/x86_64/8.3.27.*/` (или локальных архивах платформы).
- **Разработчику (`developer`):**
  - Реализовать скрипт экстракции/парсинга HTML страниц `.hbk` в структурированные записи.
  - Реализовать CLI-утилиту `1c-help` для быстрого выполнения поисковых запросов.
  - Запрещено: хранить сырой неизвлеченный HTML в целевых полях Markdown.
