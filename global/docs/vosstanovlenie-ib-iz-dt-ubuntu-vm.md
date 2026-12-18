# Восстановление информационной базы из `.dt` на Ubuntu VM

Процедура для **серверной** ИБ в кластере 1С на локальной виртуалке Parallels (PostgreSQL 16). Проверено: **июнь 2026**, платформа **8.3.27.2074** arm64, база `v8_SelfStorage_Attached`.

Связанные документы: [lokalnaya-virtualka.md](./lokalnaya-virtualka.md), [publikaciya-ib-ubuntu-apache.md](./publikaciya-ib-ubuntu-apache.md).

---

## Когда использовать

- На Mac лежит файл `*.dt` (выгрузка ИБ), его нужно развернуть в существующую серверную базу на VM.
- Подключение вида `Srvr="localhost";Ref="<имя_базы>";` (с Mac: `Srvr="ubuntu:1541";Ref="<имя_базы>";`).

**Не путать** с восстановлением пароля пользователя ИБ — см. [1c-vosstanovlenie-parolya-polzovatelya-ib.md](./1c-vosstanovlenie-parolya-polzovatelya-ib.md).

---

## Важно заранее

| Факт | Детали |
|------|--------|
| **Полная замена данных** | Восстановление в существующую БД PostgreSQL **перезаписывает** содержимое. Любые ручные бэкапы таблиц (`_backup_v8users_*` и т.п.) в этой БД **исчезнут**. |
| **connectorapi** | В типичном `.dt` с прода/офиса **нет расширения Connector** → HTTP `/hs/connectorapi/` после загрузки **404**. Это нормально. Публикация Apache (`http://10.211.55.4/<база>/`) может отвечать 200, но connectorapi заработает только после установки расширения и переопубликации. |
| **Место на диске** | `.dt` 3+ ГБ → развёрнутая БД часто 8–10 ГБ. На VM должно быть **≥15 ГБ** свободно на разделе с `/var/lib/postgresql`. |
| **Пароли** | В git **не хранить**. Нужны: пароль пользователя PostgreSQL `postgres` (задаётся на VM при настройке) и учётная запись 1С с правами администратора ИБ. |
| **Cursor / облако** | Команды выполнять в **Terminal на Mac** (`ssh ubuntu`); из облачного агента до `10.211.55.4` часто нет маршрута. |

---

## Файл `.dt` на VM

Через общую папку Parallels файл с Mac доступен без `scp`. Указывать **прямой путь к шару**, не искать по всему `/media/psf` (см. [macos-zagruzki.md](./macos-zagruzki.md)).

| Где на Mac | Путь на VM |
|------------|------------|
| `~/Downloads/` | `/media/psf/Downloads/<имя>.dt` |
| `~/Yandex.Disk.localized/Загрузки/` | `/media/psf/Yandex.Disk.Downloads/<имя>.dt` |

Примеры: `~/Downloads/1Cv8.dt` → `/media/psf/Downloads/1Cv8.dt`; `~/Yandex.Disk.localized/Загрузки/1Cv8KC.dt` → `/media/psf/Yandex.Disk.Downloads/1Cv8KC.dt`.

Проверка:

```bash
ssh ubuntu 'ls -lh /media/psf/Yandex.Disk.Downloads/*.dt'
ssh ubuntu 'ls -lh /media/psf/Downloads/*.dt'
```

**Предпочтительно:** `ibcmd` читает `.dt` **напрямую с шара** (`/media/psf/Downloads/` или `/media/psf/Yandex.Disk.Downloads/`) — развёрнутая БД ложится на диск PostgreSQL (`/dev/sdb1`, 251 ГБ), системный `/` не расходуется. Копию в `/home/parallels/` не создавать; после restore временные файлы удалять. Копия на VM — только при сбое чтения с шара (`/tmp/`).

---

## Рабочий способ: `ibcmd infobase restore`

Конфигуратор (`1cv8 DESIGNER /RestoreIB`) на VM в пакетном режиме часто даёт `The infobase user is not authenticated` (кириллица в `/N`, устаревший пароль в vrd). **Надёжнее** — прямое восстановление в PostgreSQL через `ibcmd`.

### 1. Проверить кластер и целевую ИБ

```bash
ssh ubuntu '/opt/1cv8/arm64/8.3.27.2074/rac cluster list'
ssh ubuntu '/opt/1cv8/arm64/8.3.27.2074/rac localhost:1545 infobase summary list --cluster=<CLUSTER_UUID>'
```

Имя PostgreSQL-базы обычно совпадает с `Ref` (например `v8_SelfStorage_Attached`).

### 2. Завершить сеансы в целевой ИБ

```bash
CLUSTER=<uuid_кластера>
IB=<uuid_инфобазы>
RAC=/opt/1cv8/arm64/8.3.27.2074/rac

ssh ubuntu "$RAC localhost:1545 session list --cluster=$CLUSTER --infobase=$IB" \
  | grep '^session ' | sed 's/.*: //' \
  | while read s; do
      $RAC localhost:1545 session terminate --cluster=$CLUSTER --session="$s"
    done
```

`rac` без `localhost:1545` иногда падает с `Server connection error` — указывать адрес RAS явно.

### 3. Восстановить `.dt`

Подставить пути, имена и пароли (интерактивно или из локального окружения, **не в git**):

```bash
DT="/media/psf/Yandex.Disk.Downloads/1Cv8.dt"
PG_DB="v8_SelfStorage_Attached"
IBCMD=/opt/1cv8/arm64/8.3.27.2074/ibcmd

ssh ubuntu "env DISPLAY=:0 LANG=ru_RU.UTF-8 \
  $IBCMD infobase restore \
    --dbms=PostgreSQL \
    --db-server=localhost \
    --db-name=$PG_DB \
    --db-user=postgres \
    --db-pwd='<пароль_postgres>' \
    --user='<администратор_ИБ>' \
    --password='<пароль_1С>' \
    --force \
    $DT"
```

Успех:

```text
[INFO] Importing infobase...
[INFO] Infobase imported.
```

Длительность для `.dt` ~3 ГБ — **несколько минут**. Флаг `--force` завершает активные сеансы перед импортом.

**Кодировка:** логин 1С с кириллицей передавать в скрипте на VM (UTF-8), не ломать через SSH-строку с кавычками. При сомнениях — скрипт на VM через `base64 -d` (см. кейс ниже).

### 4. Перезагрузить рабочий процесс 1С

После прямой записи в PostgreSQL старый `rphost` может держать устаревший кэш. Выключить процесс — кластер поднимет новый:

```bash
ssh ubuntu "$RAC localhost:1545 process list --cluster=$CLUSTER"   # взять process UUID
ssh ubuntu "$RAC localhost:1545 process turn-off --cluster=$CLUSTER --process=<PROCESS_UUID>"
```

Новый процесс: `started-at` — текущая дата, другой `pid`.

### 5. Проверка

```bash
# размер БД
ssh ubuntu "sudo -n -u postgres /usr/bin/psql -Atc \
  \"SELECT pg_size_pretty(pg_database_size('$PG_DB'));\""

# данные на месте (пример)
ssh ubuntu "sudo -n -u postgres /usr/bin/psql -d $PG_DB -c \
  \"SELECT relname, n_live_tup FROM pg_stat_user_tables ORDER BY n_live_tup DESC LIMIT 5;\""

# HTTP-публикация (без connectorapi)
curl -s -o /dev/null -w '%{http_code}\n' 'http://10.211.55.4/v8_SelfStorage_Attached/'
```

Вход в конфигуратор/клиент на VM — с учётной записью администратора ИБ, указанной в шаге 3.

---

## Антипаттерны (не повторять)

| Подход | Проблема |
|--------|----------|
| `1cv8 DESIGNER /RestoreIB` с `/N` через SSH | `The infobase user is not authenticated`; кириллица в имени ломается |
| Пароль из `default.vrd` для DESIGNER | В vrd учётка для HTTP-публикации; для пакетного DESIGNER/restore может не подойти |
| `ibcmd` без `--user` / `--password` | `Authentication in the infobase is required to perform the operation` |
| `ibcmd` без `--db-pwd` (от пользователя `parallels`) | `fe_sendauth: no password supplied` — нужен пароль `postgres` |
| Ожидать connectorapi сразу после `.dt` | Расширения Connector в дампе обычно нет → 404 на `/hs/connectorapi/` |

---

## Кейс: `1Cv8.dt` → `v8_SelfStorage_Attached` (2026-06-08)

| Параметр | Значение |
|----------|----------|
| Файл | `/media/psf/Home/Downloads/1Cv8.dt` (3.2 ГБ) |
| Цель | `Srvr="localhost";Ref="v8_SelfStorage_Attached";` |
| Инструмент | `ibcmd infobase restore` |
| Размер БД после | ~9525 MB (до: ~9383 MB) |
| `v8users` после | 58 строк (из загруженного DT) |
| connectorapi | 404 — расширения нет; Apache 200 |
| rphost | перезапущен через `rac process turn-off` |

---

## Если нужен connectorapi после восстановления

1. Установить/подключить расширение Connector в конфигураторе (из репозитория `v8_SelfStorage_Acc` / отдельной ИБ-расширения).
2. Обновить конфигурацию БД.
3. Переопубликовать HTTP с `publishExtensionsByDefault="true"` и учёткой в `default.vrd` — [publikaciya-ib-ubuntu-apache.md](./publikaciya-ib-ubuntu-apache.md).

---

## Шпаргалка для агента

```bash
# с Mac: прямой путь к шару, не find /media/psf
ssh ubuntu 'ls -lh /media/psf/Yandex.Disk.Downloads/1Cv8KC.dt'
ssh ubuntu 'ls -lh /media/psf/Downloads/1Cv8.dt'
# → завершить сеансы (rac localhost:1545)
# → ibcmd infobase restore --dbms=PostgreSQL ... --force <путь.dt>
# → rac process turn-off
# → проверить pg_database_size и вход в ИБ
# connectorapi 404 после .dt — ожидаемо, не чинить без установки расширения
```

*Документ: `knowledgebase/docs/`. UUID кластера/ИБ и пароли на VM могут отличаться — брать актуальные через `rac` и локальные заметки.*
