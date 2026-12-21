---
title: Сброс пользователей ИБ 1С через SQL (PostgreSQL / MSSQL) и возврат
tags:
- 1с
- postgresql
visibility: private
---

# Сброс пользователей ИБ 1С через SQL (PostgreSQL / MSSQL) и возврат

## Описание

Восстановление доступа к информационной базе 1С при утерянном пароле: таблица `v8users` (и `params` / `users.usr`) копируется в `*_old` и очищается — база открывается без авторизации; после создания нового администратора старые пользователи возвращаются. **Только на остановленной базе и после бэкапа**; полный порядок этапов — в runbook `global/docs/1c-vosstanovlenie-parolya-polzovatelya-ib.md`.

**Когда применять:** Утерян пароль администратора ИБ 1С (клиент-серверный вариант).

**Ключевые слова:** сброс пароля 1С, v8users, users.usr, params, v8usersmatkeys, восстановление доступа, PostgreSQL, MSSQL

**Источник:** `global/docs/1c-vosstanovlenie-parolya-polzovatelya-ib.md` — «Этап 1 — копия и очистка (логика)», «PostgreSQL», «Microsoft SQL Server», «PostgreSQL: вернуть users.usr (если убирали на этапе 1)»

## Код

### Логика этапа 1

```sql
-- 1) Копия (один раз; при повторном запуске — очистить копию или пересоздать)
CREATE TABLE v8users_old ... ;  -- структура как у v8users

-- 2) Перенос всех записей в копию
INSERT INTO v8users_old SELECT * FROM v8users;

-- 3) Очистка боевой таблицы (имя v8users не меняется)
TRUNCATE TABLE v8users;   -- PostgreSQL / MSSQL
-- или DELETE FROM v8users;
```

### PostgreSQL: копия и очистка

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

### PostgreSQL: проверка

```sql
SELECT (SELECT count(*) FROM v8users) AS v8users,
       (SELECT count(*) FROM v8users_old) AS v8users_old,
       (SELECT count(*) FROM params WHERE filename::text = 'users.usr') AS users_usr,
       (SELECT count(*) FROM params WHERE filename::text = 'users.usr_old') AS users_usr_old;
-- v8users=0, users_usr=0, v8users_old>0, users_usr_old=1
```

### MSSQL: копия и очистка

```sql
IF OBJECT_ID('dbo.v8users_old', 'U') IS NOT NULL
    TRUNCATE TABLE dbo.v8users_old;
ELSE
    SELECT * INTO dbo.v8users_old FROM dbo.v8users WHERE 1 = 0;

INSERT INTO dbo.v8users_old SELECT * FROM dbo.v8users;

TRUNCATE TABLE dbo.v8users;
```

### PostgreSQL: вернуть пользователей

```sql
DELETE FROM params WHERE filename::text = 'users.usr';

INSERT INTO params (filename, creation, modified, attributes, datasize, binarydata, partno)
SELECT 'users.usr', creation, modified, attributes, datasize, binarydata, partno
FROM params WHERE filename::text = 'users.usr_old';

INSERT INTO v8usersmatkeys
SELECT * FROM v8usersmatkeys_old src
WHERE NOT EXISTS (SELECT 1 FROM v8usersmatkeys m WHERE m.id = src.id);
```
