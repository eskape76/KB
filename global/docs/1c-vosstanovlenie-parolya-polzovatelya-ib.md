# Восстановление пароля пользователя информационной базы 1С

Общая процедура для **любой СУБД** (Microsoft SQL Server, PostgreSQL, и т.д.), когда нужно зайти в **конфигуратор** (или клиент) с **аутентификацией 1С:Предприятия**, а пароль забыт или мешает копия базы с прода (OS/доменная авторизация, чужие хеши).

Пользователи ИБ хранятся в служебной таблице **`v8users`** (имя одинаково на MSSQL и PostgreSQL). На файловой ИБ — отдельно; эта статья про **клиент–сервер** и **СУБД**.

---

## Главное правило

| Нужно | Нельзя |
|-------|--------|
| Очистить **боевую** таблицу `v8users` (0 строк) | **`DROP`** / **`RENAME`** таблицы `v8users` |
| Сохранить все старые записи в копии | Удалять копию, пока не проверен вход с новым паролем |
| Таблица `v8users` **всегда существует** с этим именем | «Прятать» базовую таблицу переименованием (`v8users` → `v8users_old`) |

На **PostgreSQL** платформа при старте обращается к `v8users`. Если таблицы с таким именем нет — ошибка:

`42P01: ERROR: relation "v8users" does not exist`

На MS SQL переименование иногда описывают в старых инструкциях; для **PostgreSQL** рабочая схема только: **копия `v8users_old` + пустая `v8users`**.

### Антипаттерны (не повторять)

| Действие | Почему ломается |
|----------|-----------------|
| `ALTER TABLE v8users RENAME TO v8users_old` | 1С на PG ищет таблицу **`v8users`** → `42P01: relation "v8users" does not exist` |
| `UPDATE params` → `users.usr_old` (без понимания) | Дополнительная путаница; для PG обычно **не нужно**, если делают копию + `TRUNCATE` |
| Только `TRUNCATE v8users` **без** копии строк | Откат только из полного `pg_dump` или заранее созданной `_backup_v8users_*` |
| `pg_terminate_backend` при открытом конфигураторе | «Сеанс завершён администратором», обрыв соединения |
| **`rac process turn-off` после этапа 3** или **пока открыт конфигуратор** (этапы 2–3) | Конфигуратор падает: «Сеанс работы завершён администратором», «Соединение с сервером баз данных разорвано администратором» |
| «Этап 1 = спрятать таблицу» | Неверная формулировка: этап 1 = **создать `v8users_old`, перенести строки, очистить `v8users`** |

**Правильная формулировка этапа 1:** не «прятать» и не «подменять» боевую таблицу, а **скопировать данные в `v8users_old` и обнулить `v8users`**.

---

## Схема (три этапа)

```mermaid
flowchart LR
  A[Полный бэкап БД] --> B[Этап 1: копия v8users_old + очистка v8users]
  B --> C[Этап 2: конфигуратор без пароля, новый пароль]
  C --> D[Этап 3: вернуть строки из v8users_old в v8users]
  D --> E[Проверка входа, удаление v8users_old]
```

1. **Этап 1** — в СУБД: создать таблицу-копию **`v8users_old`**, **перенести** в неё все строки из `v8users`, **очистить** `v8users` (`TRUNCATE` / `DELETE`).
2. **Этап 2** — **конфигуратор закрыт** на этапе 1; затем открыть ИБ **без пароля**, задать пароль 1С своему пользователю, **записать**, **закрыть** конфигуратор.
3. **Этап 3** — вернуть данные из `v8users_old` в `v8users` (см. ниже), снова при необходимости сменить пароль в интерфейсе.

Перед этапом 1 — **полный дамп базы** (`pg_dump`, backup MSSQL). Дополнительно — таблица с датой (хранить до явного удаления):

```sql
CREATE TABLE _backup_v8users_YYYYMMDD AS SELECT * FROM v8users;
```

Имеет смысл иметь **и** `v8users_old` (рабочая копия для этапа 3), **и** `_backup_v8users_*` (архив на случай ошибок этапа 1).

---

## Этап 1 — копия и очистка (логика)

Псевдокод (одинаковый смысл для любой СУБД):

```sql
-- 1) Копия (один раз; при повторном запуске — очистить копию или пересоздать)
CREATE TABLE v8users_old ... ;  -- структура как у v8users

-- 2) Перенос всех записей в копию
INSERT INTO v8users_old SELECT * FROM v8users;

-- 3) Очистка боевой таблицы (имя v8users не меняется)
TRUNCATE TABLE v8users;   -- PostgreSQL / MSSQL
-- или DELETE FROM v8users;
```

Имена:

- **`v8users`** — боевая таблица, **пустая**, имя **не трогаем**.
- **`v8users_old`** — полная копия данных до сброса.

Связанные объекты на PostgreSQL (часто нужны **все** пункты):

| Объект | Этап 1 | Этап 3 |
|--------|--------|--------|
| `v8users` | `TRUNCATE` (таблица **остаётся**) | `INSERT` из `v8users_old` |
| `v8usersmatkeys` | `TRUNCATE` | восстановить из `v8usersmatkeys_old` (если создавали) |
| `params` → `users.usr` | копия в `users.usr_old`, **удалить** `users.usr` | вернуть строку `users.usr` из `users.usr_old` |

Без удаления **`users.usr`** конфигуратор **часто всё равно запрашивает пароль**, хотя `count(*)` в `v8users` = 0 (кейс `v8_Debet51_ControlCenter`, 2026-06).

### PostgreSQL

Все сеансы 1С к этой базе **закрыты**. После SQL этапа 1 — **`rac process turn-off`** (сброс кэша `rphost`), **только если конфигуратор закрыт**. `pg_terminate_backend` — **только** для зависших соединений, **не** пока открыт конфигуратор.

**`rac process turn-off` в сценарии сброса пароля:**

| Когда | Действие |
|-------|----------|
| После **этапа 1** (SQL), все сеансы закрыты | **Можно** `process turn-off` — иначе кэш `rphost` держит старый `users.usr` |
| **Этапы 2–3**, конфигуратор открыт или пользователь в нём работает | **Нельзя** `process turn-off` — конфигуратор обрывается |
| После **этапа 3** (SQL восстановил `v8users`) | **Не нужен** `process turn-off` — пользователь сразу заходит в конфигуратор и меняет пароль |

Проверено: **июнь 2026**, `hhhrm_dubai_karasev` на Ubuntu VM — лишний `turn-off` после этапа 3 рвёт сеанс конфигуратора.

```sql
-- архив с датой (опционально, не удалять до успешного входа)
CREATE TABLE IF NOT EXISTS _backup_v8users_YYYYMMDD AS SELECT * FROM v8users;

CREATE TABLE IF NOT EXISTS v8users_old (LIKE v8users INCLUDING ALL);
TRUNCATE TABLE v8users_old;
INSERT INTO v8users_old SELECT * FROM v8users;
TRUNCATE TABLE v8users;

CREATE TABLE IF NOT EXISTS v8usersmatkeys_old (LIKE v8usersmatkeys INCLUDING ALL);
TRUNCATE TABLE v8usersmatkeys_old;
INSERT INTO v8usersmatkeys_old SELECT * FROM v8usersmatkeys;
TRUNCATE TABLE v8usersmatkeys;

DELETE FROM params WHERE filename::text = 'users.usr_old';
INSERT INTO params (filename, creation, modified, attributes, datasize, binarydata, partno)
SELECT 'users.usr_old', creation, modified, attributes, datasize, binarydata, partno
FROM params WHERE filename::text = 'users.usr';
DELETE FROM params WHERE filename::text = 'users.usr';
```

Проверка:

```sql
SELECT (SELECT count(*) FROM v8users) AS v8users,
       (SELECT count(*) FROM v8users_old) AS v8users_old,
       (SELECT count(*) FROM params WHERE filename::text = 'users.usr') AS users_usr,
       (SELECT count(*) FROM params WHERE filename::text = 'users.usr_old') AS users_usr_old;
-- v8users=0, users_usr=0, v8users_old>0, users_usr_old=1
```

На VM после SQL:

```bash
CLUSTER=<uuid>
RAC=/opt/1cv8/arm64/8.3.27.2074/rac
ssh ubuntu "$RAC localhost:1545 process list --cluster=$CLUSTER"   # UUID процесса
ssh ubuntu "$RAC localhost:1545 process turn-off --cluster=$CLUSTER --process=<PROCESS_UUID>"
```

**Не путать:** копия `users.usr` → `users.usr_old` в таблице **`params`** (имя файла в БД) — это **не** `RENAME` таблицы `v8users`.

### Microsoft SQL Server

```sql
IF OBJECT_ID('dbo.v8users_old', 'U') IS NOT NULL
    TRUNCATE TABLE dbo.v8users_old;
ELSE
    SELECT * INTO dbo.v8users_old FROM dbo.v8users WHERE 1 = 0;

INSERT INTO dbo.v8users_old SELECT * FROM dbo.v8users;

TRUNCATE TABLE dbo.v8users;
```

Имя базы и схема (`dbo`) — по факту в вашей ИБ.

---

## Этап 2 — конфигуратор

1. Убедиться, что **нет** активных сеансов 1С к этой ИБ.
2. Запустить **конфигуратор**, выбрать информационную базу.
3. Вход **без пароля** (список пользователей ИБ пуст в `v8users`).
4. **Администрирование → Пользователи** (пользователи ИБ): включить **Аутентификация 1С:Предприятия**, задать **пароль**, **Записать**.
5. Перед этапом 3 конфигуратор **лучше закрыть** (меньше блокировок). Если пользователь **уже в конфигураторе** и просит восстановить — этап 3 можно выполнить **без** `pg_terminate_backend`, чтобы не оборвать сеанс.

**Не вызывать `rac process turn-off`** на этапах 2–3, пока пользователь в конфигураторе или сразу после SQL этапа 3.

---

## Этап 3 — вернуть старых пользователей ИБ

Конфигуратор **закрыт** (или сеанс завершён через `session terminate`, **не** через `process turn-off`, если пользователь просит восстановить список и сам сменит пароль). После SQL — **без** `rac process turn-off`.

После этапа 2 в `v8users` может появиться одна новая строка (ваш пользователь). Возврат из копии:

```sql
INSERT INTO v8users
SELECT * FROM v8users_old o
WHERE NOT EXISTS (SELECT 1 FROM v8users v WHERE v.id = o.id);
```

(PostgreSQL: поле первичного ключа — обычно `id`; уточните `\d v8users`.)

Либо полная замена (если в `v8users` только что созданный пользователь и конфликтов не будет):

```sql
TRUNCATE TABLE v8users;
INSERT INTO v8users SELECT * FROM v8users_old;
```

Затем в конфигураторе **сменить пароль** своему пользователю (вернулись старые хеши с копии базы; пароль, заданный на пустой `v8users`, может не совпадать с нужным входом).

### PostgreSQL: вернуть `users.usr` (если убирали на этапе 1)

```sql
DELETE FROM params WHERE filename::text = 'users.usr';

INSERT INTO params (filename, creation, modified, attributes, datasize, binarydata, partno)
SELECT 'users.usr', creation, modified, attributes, datasize, binarydata, partno
FROM params WHERE filename::text = 'users.usr_old';

INSERT INTO v8usersmatkeys
SELECT * FROM v8usersmatkeys_old src
WHERE NOT EXISTS (SELECT 1 FROM v8usersmatkeys m WHERE m.id = src.id);
```

(`v8usersmatkeys_old` — только если создавали на этапе 1.)

### Если нет `v8users_old`, есть только `_backup_v8users_*`

Так бывает, если этап 1 делали только `TRUNCATE` + архивная таблица. Восстановление (PostgreSQL):

```sql
INSERT INTO v8users
SELECT * FROM _backup_v8users_YYYYMMDD src
WHERE NOT EXISTS (SELECT 1 FROM v8users v WHERE v.id = src.id);
```

Проверка: `SELECT count(*) FROM v8users;` — должно совпадать с числом строк в бэкапе.

Удаление `_backup_v8users_*` и `v8users_old` — **только после** успешного входа и смены пароля:

```sql
DROP TABLE IF EXISTS v8users_old;
DROP TABLE IF EXISTS _backup_v8users_YYYYMMDD;
```

---

## Частые ошибки

| Симптом | Причина | Действие |
|---------|---------|----------|
| `relation "v8users" does not exist` | Переименовали/удалили `v8users` | Вернуть имя: `ALTER TABLE v8users_old RENAME TO v8users` или восстановить из дампа |
| Запрос пароля при пустой `v8users` | Остался `users.usr` в `params` и/или кэш `rphost` | Этап 1: удалить `users.usr` (копия в `users.usr_old`); `rac process turn-off` |
| «Сеанс завершён администратором» / «Соединение с сервером БД разорвано администратором» | `pg_terminate_backend`, **`rac process turn-off`** или **`session terminate`** при открытом конфигураторе | Не рвать rphost/сеансы на этапах 2–3; `turn-off` только после этапа 1 |
| Дубликаты при `INSERT` из `v8users_old` | Уже создан пользователь на этапе 2 | `INSERT … WHERE NOT EXISTS` или осознанный `TRUNCATE` + полная вставка |

---

## Чеклист для агента / автоматизации

Перед SQL к базе 1С:

1. Прочитать эту статью; **не** использовать `RENAME v8users` на PostgreSQL.
2. Уточнить у пользователя: этап 1, 2 или 3; **открыт ли конфигуратор**.
3. Этап 1: `CREATE v8users_old` → `INSERT … SELECT` → `TRUNCATE v8users`; при необходимости `_backup_v8users_*`; **`rac process turn-off` только здесь**, если все сеансы закрыты.
4. **Не** вызывать `pg_terminate_backend` и **не** `rac process turn-off`, если пользователь в конфигураторе (этапы 2–3).
5. Этап 3: `INSERT` из `v8users_old` **или** из `_backup_v8users_*`; **без** `process turn-off` после SQL.
6. Бэкапы не `DROP`, пока пользователь не подтвердил вход.
7. После этапа 3 напомнить: **сменить пароль** своему пользователю в конфигураторе.

Критерий успеха: вход в ИБ (конфигуратор/клиент) с паролем 1С, `count(*)` в `v8users` восстановлен.

---

## Скрипты (пример для локальной ВМ)

В репозитории **v8_SelfStorage_Acc** (`~/Documents/Cursor/v8_SelfStorage_Acc`):

| Скрипт | Назначение |
|--------|------------|
| `scripts/hhhrm_31_karasev_clear_users_stage1.sh` | Этап 1: `v8users_old` + очистка `v8users` |
| `scripts/hhhrm_31_karasev_restore_users_stage3.sh` | Этап 3: вставка из `v8users_old` |

Переменная `DB=имя_базы` для других ИБ на той же ВМ.

---

## Связанные документы

- [Локальная виртуалка Ubuntu (Parallels)](lokalnaya-virtualka.md) — SSH, PostgreSQL 16, база `hhhrm_31_karasev`, команды на ВМ.
