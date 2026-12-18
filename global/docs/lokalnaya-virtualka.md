# Локальная виртуалка Ubuntu (Parallels)

Документация по dev-среде **1С + PostgreSQL** на Ubuntu в Parallels Desktop. С Mac ВМ доступна только в сети хоста (`10.211.55.x`); из облачных агентов Cursor до неё обычно **нет маршрута**.

**«Загрузки» на Mac** (`~/Downloads` и `Yandex.Disk.localized/Загрузки`) — см. [macos-zagruzki.md](./macos-zagruzki.md).

**Перед инфраструктурной работой** — проверка свободного места на Mac и VM (оба диска): [proverka-svobodnogo-mesta.md](./proverka-svobodnogo-mesta.md).

**Тонкий клиент CLI + `/Execute` внешних обработок** на VM: [1c-tonkiy-klient-cli-ubuntu-vm.md](./1c-tonkiy-klient-cli-ubuntu-vm.md). **Client Bridge** тем же способом: [connectorapi/client-bridge-zapusk-cli.md](./connectorapi/client-bridge-zapusk-cli.md).

Связанные файлы в репозитории **v8_SelfStorage_Acc** (`~/Documents/Cursor/v8_SelfStorage_Acc`):

- `default.vrd` — публикация `v8_SelfStorage_Attached` (кластер `ubuntu:1541`)
- `scripts/connectorapi_1c.py` — HTTP-запросы к connectorapi
- [Восстановление пароля пользователя ИБ 1С](1c-vosstanovlenie-parolya-polzovatelya-ib.md) — общая процедура (любая СУБД)
- [Восстановление ИБ из `.dt`](vosstanovlenie-ib-iz-dt-ubuntu-vm.md) — загрузка дампа на VM (`ibcmd infobase restore`)
- `scripts/hhhrm_31_karasev_clear_users_stage1.sh` — этап 1 на ВМ (копия `v8users_old` + очистка `v8users`)
- `scripts/hhhrm_31_karasev_restore_users_stage3.sh` — этап 3 (вернуть строки из `v8users_old`)

---

## Сеть и роли

| Параметр | Значение |
|----------|----------|
| Гипервизор | Parallels Desktop |
| IP ВМ (типично) | `10.211.55.4` |
| SSH-алиас на Mac | `ubuntu` → `~/.ssh/config` |
| Пользователь Linux | `parallels` |
| Кластер 1С (порт) | `ubuntu:1541` / `10.211.55.4:1541` |
| HTTP-публикации | `http://10.211.55.4/<имя_базы>/` |
| Платформа 1С | 8.3.27.2074 (arm64) |
| PostgreSQL | 16, данные на `/var/lib/postgresql/16/main` |

Проверка с Mac:

```bash
ping -c 2 10.211.55.4
nc -vz 10.211.55.4 22
nc -vz 10.211.55.4 1541
ssh ubuntu 'hostname -I'
```

---

## SSH с Mac

Рекомендуется вход **по ключу**, без пароля в репозитории и в `~/.ssh/config`.

### Первичная настройка

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_parallels -C "parallels-vm"

ssh-copy-id -i ~/.ssh/id_ed25519_parallels.pub parallels@10.211.55.4
```

### `~/.ssh/config` (пример)

```sshconfig
Host ubuntu
    HostName 10.211.55.4
    User parallels
    IdentityFile ~/.ssh/id_ed25519_parallels
    IdentitiesOnly yes
```

Проверка:

```bash
ssh ubuntu 'uname -a'
```

---

## PostgreSQL без пароля в неинтерактивном SSH

Чтобы с Mac работали команды вида `ssh ubuntu "sudo -u postgres psql …"`, на ВМ настроено правило sudo (файл в `/etc/sudoers.d/`, **после** общих правил, например `zzz-parallels-postgres-psql`):

```text
parallels ALL=(postgres) NOPASSWD: /usr/bin/psql
```

Проверка на ВМ:

```bash
sudo -n -l
which psql   # должен быть /usr/bin/psql (через pg_wrapper)
```

Список баз с Mac:

```bash
ssh ubuntu "sudo -n -u postgres /usr/bin/psql -Atc \"SELECT datname FROM pg_database WHERE datistemplate = false ORDER BY 1;\""
```

Полный список:

```bash
ssh ubuntu "sudo -n -u postgres /usr/bin/psql -c '\l'"
```

### Размеры баз (ориентир, логический размер)

| База PostgreSQL | ~размер |
|-----------------|--------|
| v8_SelfStorage_Attached | 9.4 GB |
| v8_SelsfStorage_Acc | 8.7 GB |
| v8_SelfStorage_Acc_Prod | 2.2 GB |
| v8_Connector_Extension | 39 MB |
| v8_ControlCenter | 15 MB |
| v8_Debet51_ControlCenter | ~8.3 GB (июнь 2026, из `1Cv8KC.dt`) |
| hhhrm_31_karasev | (ЗУП, отдельная задача) |

Каталог данных кластера на диске: порядка **21 GB** на разделе `sdb1` (`/var/lib/postgresql/16/main`).

---

## Информационные базы 1С

Реестр клиента: `/home/parallels/.1C/1cestart/ibases.v8i`

Просмотр с Mac:

```bash
ssh ubuntu 'cat /home/parallels/.1C/1cestart/ibases.v8i'
```

### Серверные (localhost / кластер)

| Имя в списке | Ref |
|--------------|-----|
| v8_Connector_Extension | v8_Connector_Extension |
| v8_SelsfStorage_Acc | v8_SelsfStorage_Acc *(опечатка в имени)* |
| v8_ControlCenter | v8_ControlCenter |
| **v8_SelfStorage_Attached** | **v8_SelfStorage_Attached** |
| v8_Debet51_ControlCenter | v8_Debet51_ControlCenter |
| hhbuh.30.plc | hhbuh.30.plc |
| hhhrm_31_karasev | hhhrm_31_karasev |
| hhrm_uz_ekarasev | hhrm_uz_ekarasev *(ЗУП Узбекистан, см. [zup-uzbekistan-hhrm-uz-ekarasev.md](./zup-uzbekistan-hhrm-uz-ekarasev.md))* |

Строка подключения: `Srvr=localhost;Ref=<имя>` или с Mac через DNS: `Srvr=ubuntu:1541;Ref=<имя>`.

### Общие папки Parallels (`/media/psf`)

| Шар на VM | Путь на Mac |
|-----------|-------------|
| `/media/psf/Downloads` | `~/Downloads` |
| `/media/psf/Documents` | `~/Documents` |
| **`/media/psf/Yandex.Disk.Downloads`** | **`~/Yandex.Disk.localized/Загрузки`** |
| `/media/psf/Обработки1С` | `~/Yandex.Disk.localized/Обработки1С` |

Корень `Yandex.Disk.localized` целиком **не** проброшен. Для `.dt` в Яндекс.Загрузках — `/media/psf/Yandex.Disk.Downloads/<имя>.dt`, не `find /media/psf`. Подробнее: [macos-zagruzki.md](./macos-zagruzki.md).

### Файловые ИБ (через `/media/psf/...`)

| Имя | Путь |
|-----|------|
| Infobase | `/media/psf/Documents/1C/TestBase` |
| ЗУП ХХ + Коннектор | `/media/psf/Documents/ЗУПХХ` |
| v8_SelfStorage_Acc_Prod | `/media/psf/Documents/v8_SelfStorage_Acc_Prod` |
| v8_Connector_Extension_File | `/media/psf/Documents/v8_Connector_Extension_File` |
| … | см. полный `ibases.v8i` |

Службы кластера (`ras`, `srv1cv83`) на момент обследования могли быть **остановлены** — список из реестра клиента; для `rac` нужен запущенный сервер 1С.

Управление кластером из CLI (`rac`, сеансы, запрет регламентных заданий): [rac-upravlenie-klasterom-ubuntu-vm.md](./rac-upravlenie-klasterom-ubuntu-vm.md).

---

## SelfStorage и connectorapi (основная база проекта)

| Что | Значение |
|-----|----------|
| База для разработки/аналитики | **v8_SelfStorage_Attached** |
| HTTP | `http://10.211.55.4/v8_SelfStorage_Attached/` |
| connectorapi | `http://10.211.55.4/v8_SelfStorage_Attached/hs/connectorapi/execquery` |
| Токен (query) | `cursor` → `.../execquery?token=cursor` |
| Публикация в репо | `default.vrd` → `base="/v8_SelfStorage_Attached"`; **Usr/Pwd в `ib`** (см. ниже) |

Проверка связи:

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
export CONNECTOR_BASE='http://10.211.55.4/v8_SelfStorage_Attached/hs/connectorapi/execquery'
export CONNECTOR_TOKEN=cursor
python3 scripts/connectorapi_1c.py query 'выбрать первые 1 Ссылка из Справочник.Организации'
```

Имена вроде `v8_SelfStorage_Acc_Attached` в HTTP-пути **не использовались** — рабочая публикация `v8_SelfStorage_Attached`.

**Учётная запись в публикации:** на VM логин и пароль 1С для HTTP/connectorapi задаются в **`default.vrd`** (`Usr`, `Pwd` в атрибуте `ib`), не в Apache. При запросе «опубликовать connectorapi на виртуалке» — предлагать зашить их в vrd → [publikaciya-ib-ubuntu-apache.md](./publikaciya-ib-ubuntu-apache.md).

Office-базы (`office.profaliance.ru`, профили `ekarasev` / `profaliance`) и **SelfStorage PROD** (`darkwing_prod`, scloud) — см. [connectorapi-endpoints.md](./connectorapi-endpoints.md).

### hhhrm_31_karasev (ЗУП на VM)

Конфигурация: загрузка `.cf` и выгрузка в файлы — [zagruzka-cf-v-ib-ubuntu-vm.md](./zagruzka-cf-v-ib-ubuntu-vm.md), [vygruzka-konfiguracii-v-fayly-ubuntu-vm.md](./vygruzka-konfiguracii-v-fayly-ubuntu-vm.md). Частичная загрузка/выгрузка (любой каталог XML, не целиком) — [chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md](./chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md).

| Что | Значение |
|-----|----------|
| HTTP | `http://10.211.55.4/hhhrm_31_karasev/` |
| connectorapi | `http://10.211.55.4/hhhrm_31_karasev/hs/connectorapi/execquery` |
| Профиль скрипта | `hhhrm_vm` |
| Публикация | **на VM** (2026-05): `/var/www/hhhrm_31_karasev/` — [publikaciya-ib-ubuntu-apache.md](./publikaciya-ib-ubuntu-apache.md) |
| Шаблон vrd (Mac) | `v8_SelfStorage_Acc/default.hhhrm_31_karasev.vrd` → `scp` на Ubuntu |

```bash
python3 scripts/connectorapi_1c.py --profile hhhrm_vm query 'выбрать первые 1 1 Поле'
```

### hhrm_uz_ekarasev (ЗУП Узбекистан на VM)

Полный паспорт (`.dt`, хран stage, креды, `hrm_dev_uz`): **[zup-uzbekistan-hhrm-uz-ekarasev.md](./zup-uzbekistan-hhrm-uz-ekarasev.md)**.

| Что | Значение |
|-----|----------|
| Ref / PG | `hhrm_uz_ekarasev` |
| Логин ИБ | `Субботин Павел` (без пароля) |
| Хранилище | `http://repository.profaliance.ru/8.5.1.1302/conf.1ccr/hhhrm_uz_karasev_stage` |
| Пользователь храна | `icpm-vm-esk02@hhhrm_uz_karasev_stage` (без пароля) |
| XML | `ЗУПХХ/hrm_dev_uz` |
| HTTP / connectorapi | нет |

---

## Сброс пароля / пользователи ИБ (hhhrm_31_karasev)

Полная процедура (PostgreSQL, MS SQL, антипаттерны, чеклист для агента): **[1c-vosstanovlenie-parolya-polzovatelya-ib.md](1c-vosstanovlenie-parolya-polzovatelya-ib.md)**.

Кратко для этой ВМ: **не переименовывать** `v8users`; создать **`v8users_old`**, **перенести** туда все строки, **`TRUNCATE v8users`**. Не «прятать» боевую таблицу.

### Успешный кейс (май 2026, hhhrm_31_karasev)

| Факт | Значение |
|------|----------|
| ИБ | `Srvr=ubuntu:1541;Ref=hhhrm_31_karasev`, PostgreSQL 16 |
| Проблема | Запрос пароля / пустой `v8users` после неудачной загрузки DT; попытки `RENAME v8users` → `42P01` |
| Рабочее восстановление | `INSERT INTO v8users SELECT * FROM _backup_v8users_20260521` (**3053** строки), бэкап **не удалять** |
| После восстановления | В конфигураторе **снова задать пароль 1С** своему пользователю → вход в базу OK |

Ошибочные шаги (не повторять): `RENAME v8users` → `v8users_old`; `users.usr` → `users.usr_old`; `pg_terminate_backend` при открытом конфигураторе.

**Текущее состояние (после успешного входа):** `v8users` ≈ **3053** строк; таблица **`_backup_v8users_20260521`** — **3053** строк, **оставить** до явного решения удалить.

### Этап 1 на ВМ (все сеансы 1С закрыты)

```bash
ssh ubuntu "sudo -n -u postgres psql -d hhhrm_31_karasev -v ON_ERROR_STOP=1 -c \"
CREATE TABLE IF NOT EXISTS v8users_old (LIKE v8users INCLUDING ALL);
TRUNCATE TABLE v8users_old;
INSERT INTO v8users_old SELECT * FROM v8users;
TRUNCATE TABLE v8users;
SELECT count(*) AS v8users, (SELECT count(*) FROM v8users_old) AS v8users_old;
\""
```

Или скрипт: `v8_SelfStorage_Acc/scripts/hhhrm_31_karasev_clear_users_stage1.sh` (на ВМ под `postgres` / через `ssh ubuntu`).

Дополнительный архив с датой (если нужен): `_backup_v8users_YYYYMMDD` — `CREATE TABLE … AS SELECT *` **до** очистки, см. общую статью.

### Этап 2

Конфигуратор → `hhhrm_31_karasev` → без пароля → пароль 1С → **Записать** → закрыть.

### Этап 3

Из **`v8users_old`** (если этап 1 делали по схеме):

```bash
ssh ubuntu "sudo -n -u postgres psql -d hhhrm_31_karasev -v ON_ERROR_STOP=1 -c \"
INSERT INTO v8users
SELECT * FROM v8users_old src
WHERE NOT EXISTS (SELECT 1 FROM v8users v WHERE v.id = src.id);
\""
```

Из **`_backup_v8users_20260521`** (если `v8users_old` нет — как в кейсе 2026):

```bash
ssh ubuntu "sudo -n -u postgres psql -d hhhrm_31_karasev -v ON_ERROR_STOP=1 -c \"
INSERT INTO v8users
SELECT * FROM _backup_v8users_20260521 src
WHERE NOT EXISTS (SELECT 1 FROM v8users v WHERE v.id = src.id);
\""
```

Скрипт: `hhhrm_31_karasev_restore_users_stage3.sh` (источник по умолчанию — `v8users_old`; для `_backup_*` — SQL выше).

**Не** использовать `pg_terminate_backend`, если пользователь **в конфигураторе** и просит восстановить строки.

**Не** вызывать `rac process turn-off` после этапа 3 и пока открыт конфигуратор (этапы 2–3) — сеанс рвётся. `turn-off` только после этапа 1, когда все сеансы закрыты. См. [1c-vosstanovlenie-parolya-polzovatelya-ib.md](1c-vosstanovlenie-parolya-polzovatelya-ib.md).

После вставки: в конфигураторе **сменить пароль** своему пользователю → проверить вход.

### Проверка состояния

```bash
ssh ubuntu "sudo -n -u postgres psql -d hhhrm_31_karasev -c \"
SELECT (SELECT count(*) FROM v8users) AS v8users,
       (SELECT count(*) FROM v8users_old) AS v8users_old
WHERE to_regclass('v8users_old') IS NOT NULL
UNION ALL
SELECT (SELECT count(*) FROM v8users),
       (SELECT count(*) FROM _backup_v8users_20260521)
WHERE to_regclass('_backup_v8users_20260521') IS NOT NULL;\""
```

---

## Ограничения для Cursor / CI

- До `10.211.55.4` среда агента часто **не достучится** (таймаут) — команды нужно выполнять в **Terminal на Mac**.
- Пароли SSH, PostgreSQL и 1С **не хранить** в git; учётные данные из `default.vrd` — только локально.
- `sudo` для `pg_dump` / `du` без отдельного NOPASSWD с Mac неинтерактивно не пройдёт — для дампов заходить на ВМ интерактивно или расширить sudoers осознанно.

---

## Полезные команды (шпаргалка)

```bash
# SSH
ssh ubuntu

# 1С: реестр баз
ssh ubuntu 'cat ~/.1C/1cestart/ibases.v8i'

# PostgreSQL: список баз
ssh ubuntu "sudo -n -u postgres psql -c '\l'"

# PostgreSQL: размеры
ssh ubuntu "sudo -n -u postgres psql -Atc \"
  SELECT datname, pg_size_pretty(pg_database_size(datname))
  FROM pg_database WHERE datistemplate = false ORDER BY 1;\""

# HTTP-публикация SelfStorage
curl -s -o /dev/null -w '%{http_code}\n' --connect-timeout 5 \
  'http://10.211.55.4/v8_SelfStorage_Attached/'

# Кластер 1С
nc -vz 10.211.55.4 1541
```

---

*Документ в `~/Documents/Cursor/knowledgebase/docs/`. IP и состав баз могут меняться — при смене сети Parallels проверьте `hostname -I` на ВМ.*
