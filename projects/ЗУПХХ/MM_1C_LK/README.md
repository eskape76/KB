# MM_1C_LK — локальное зеркало канала Mattermost «1C_ЛК»

Сервер: `https://mattermost.pyn.ru`
Канал: `1C_ЛК` (имя в URL `1c_`, id `deyb3ybp53bh8gdhozniziem7w`, приватный, тип `P`)
Команда (team): `guests`

## Назначение

Локальная копия канала для поиска и анализа сообщений ассистентом. Структура оптимизирована под чтение AI: треды собраны в отдельные `.md` + `.json`, авторы и таймстемпы разрезолвлены, есть плоский индекс.

## Как устроено

```
MM_1C_LK/
├── sync.py                 # синхронизатор (Python 3, только stdlib)
├── state.json              # {last_sync_at, posts_count, ...} — состояние инкремента
├── users.json              # кэш авторов: user_id -> {имя, username, email, должность}
├── index.jsonl             # построчный индекс всех постов (id, время, автор, превью)
├── raw/
│   ├── posts/<post_id>.json        # сырые ответы API (источник истины)
│   └── files_meta/<file_id>.json   # метаданные вложений
├── threads/<YYYY-MM>/<root_id>.md  # тред в markdown — для AI/человека
├── threads/<YYYY-MM>/<root_id>.json # тот же тред в структурированном виде
└── files/<YYYY-MM>/<root_id>/<file_id>__<имя>  # бинарные вложения
```

Группировка по `YYYY-MM` (месяц создания корневого поста).

## Команды

```bash
# Первичная заливка
python3 sync.py init

# Инкрементальное обновление
python3 sync.py sync

# Состояние
python3 sync.py info

# Пересборка markdown без API
python3 sync.py rebuild-md
```
