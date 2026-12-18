# Синтаксис-Помощник 1С в PostgreSQL (Ubuntu VM)

База данных и утилита CLI для быстрого доступа членов Экипажа к официальной справке и Синтаксис-Помощнику 1С:Предприятия (8.3.27+) без засорения git-репозитория тысячами мелких файлов.

---

## 1. Архитектура решения

- **Сервер СУБД:** PostgreSQL 16 на Ubuntu VM (`10.211.55.4` / SSH-алиас `ubuntu`).
- **База данных:** `v8_docs`
- **Схема данных:** `syntax_helper`
- **Источник данных:** штатные файлы `.hbk` из каталогов платформы `/opt/1cv8/arm64/<версия>/...` на VM.
- **Инструменты:**
  - `scripts/syntax_helper/hbk_extractor.py` — распаковка V8-контейнеров `.hbk`, нормализация HTML в Markdown.
  - `scripts/syntax_helper/db_loader.py` — загрузка распарсенных данных в PostgreSQL.
  - `scripts/syntax_helper/cli.py` (или симлинк `bin/1c-help`) — консольный клиент быстрого поиска.

---

## 2. Структура БД (`syntax_helper`)

| Таблица | Назначение |
|---------|------------|
| `versions` | Релизы платформы (`8.3.27.2074`, флаг `is_default`) |
| `categories` | Разделы справки (Глобальный контекст, Прикладные объекты и др.) |
| `objects` | Типы, менеджеры, объекты, системные перечисления |
| `members` | Конструкторы, свойства, методы, события объектов |
| `member_relations` | Связи типов и членов с контекстами доступности |

### Индексы поиска
- B-Tree по именам объектов и методов (RU / EN).
- GIN (`pg_trgm`) для нечёткого поиска при опечатках (`ТаблицЗначений.НайтиСтроки` → `ТаблицаЗначений.НайтиСтроки`).
- GIN (`tsvector`, русский словарь `russian`) для полнотекстового поиска по описаниям.

---

## 3. Команды CLI для Экипажа (`1c-help`)

Утилита доступна на Mac и может вызываться напрямую через Python:

```bash
python3 ~/Documents/Cursor/v8_ControlCenter/scripts/syntax_helper/cli.py <команда> [параметры]
```

### 3.1. Поиск элементов (`search`)
Поддерживает точный, нечёткий и англоязычный поиск:

```bash
# Поиск метода
python3 scripts/syntax_helper/cli.py search "ТаблицаЗначений.НайтиСтроки"

# Поиск при опечатках (триграммы)
python3 scripts/syntax_helper/cli.py search "ТаблицЗначений.Найти"

# Поиск по глобальному контексту
python3 scripts/syntax_helper/cli.py search "Сообщить"

# Поиск по англоязычному имени
python3 scripts/syntax_helper/cli.py search "Array.Insert"
```

### 3.2. Получение статьи в формате Markdown (`get`)
Выводит готовую нормализованную карточку с описанием, контекстом доступности, параметрами и примерами:

```bash
python3 scripts/syntax_helper/cli.py get "Массив.Вставить"
python3 scripts/syntax_helper/cli.py get "Запрос.Текст"
python3 scripts/syntax_helper/cli.py get "Сообщить"
```

### 3.3. Просмотр структуры типа (`type`)
Выводит полный список конструкторов, свойств, методов и событий типа:

```bash
python3 scripts/syntax_helper/cli.py type "Запрос"
python3 scripts/syntax_helper/cli.py type "ТаблицаЗначений"
```

---

## 4. Регламент добавления новой версии платформы (например, 8.3.28+)

При установке нового релиза платформы на Ubuntu VM:

1. **Проверить наличие `.hbk` на VM:**
   ```bash
   ssh ubuntu 'find /opt/1cv8/ -name "*.hbk"'
   ```

2. **Запустить экстрактор и загрузчик:**
   ```bash
   python3 scripts/syntax_helper/db_loader.py \
     --hbk-dir /opt/1cv8/arm64/8.3.28.XXXX/ \
     --version 8.3.28.XXXX \
     --set-default
   ```

3. **Проверить наполнение:**
   ```bash
   python3 scripts/syntax_helper/cli.py search "Массив.Вставить" --version 8.3.28.XXXX
   ```
