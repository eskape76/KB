---
title: Сервис attendance (ADMS) на AdminVPS
tags:
- odoo
- система
visibility: private
---

# Сервис attendance (ADMS) на AdminVPS

Документ описывает контур, который принимает отметки с терминала ZKTeco SpeedFace-V5L и передаёт их в тестовый Odoo. Сверка с сервером: **24 Декабря 2026**.

Сейчас Odoo забирает очередь напрямую у `zkteco-adms` по HTTPS API. **В перспективе** будет выполнен переход на очередь **Kafka**: Odoo перестанет общаться с `zkteco-adms` напрямую и будет получать события из Kafka. Подробности — в разделе «Перспектива: очередь Kafka».

## 1. Назначение

Сервис **zkteco-adms** — публичный приёмник протокола **Attendance PUSH / ADMS (iClock)**.

Он делает три вещи:

1. Принимает от терминала handshake, журнал отметок, карточки пользователей и фото события.
2. Складывает каждую отметку и каждое фото в файловую очередь **Outbox**.
3. Отдаёт очередь потребителю (сейчас — Odoo) по HTTPS API с Bearer-токеном.

Очередь подтверждается явно: после успешной записи у потребителя файл переезжает из `Outbox` в `Confirmed`.

Текущий терминал в контуре:

| Поле | Значение |
|---|---|
| Модель | SpeedFace-V5L |
| SN | `SYZ8251800690` |
| Прошивка | `ZAM180-NF50VA-Ver3.4.9` |
| Push | `Ver 2.0.33S-20220623` |
| Связь | Ethernet |
| Протокол PUSH устройства | 2.4.1, тип `att` |

Связанные материалы: [adms-logger README](adms-logger/README.md), [AdminVPS / nginx](protocol/00-adminvps-nginx-ссылка.md), [juntonia_adms_attendance](../../../addons/juntonia_adms_attendance/README.md).

## 2. Архитектура

### 2.1. Текущая схема

```mermaid
flowchart LR
  Term["SpeedFace-V5L<br/>SN SYZ8251800690"]
  Nginx["nginx :80 / :443"]
  Adms["zkteco-adms<br/>127.0.0.1:8101"]
  Outbox["Outbox JSON"]
  Confirmed["Confirmed JSON"]
  Photos["photos/*.jpg"]
  Odoo["Odoo 19 TEST<br/>erp.juntoya.com"]
  Staging["adms.punch.raw"]

  Term -->|"PUSH /iclock/*"| Nginx
  Nginx --> Adms
  Adms --> Outbox
  Adms --> Photos
  Odoo -->|"Bearer /adms/outbox/*"| Nginx
  Nginx --> Adms
  Odoo --> Staging
  Adms -->|"ack"| Confirmed
```

Граница ответственности сейчас:

- **Терминал** идентифицирует человека (лицо / палец / карта / пароль) и сам инициирует HTTP к серверу.
- **AdminVPS** принимает PUSH, хранит сырые события, отдаёт очередь.
- **Odoo** забирает очередь в staging-таблицу напрямым pull к `/adms/`. Проведение отметок в `hr.attendance` (check-in / check-out) в текущем контуре ещё не делается: модуль кладёт записи в `adms.punch.raw`.

### 2.2. Перспектива: очередь Kafka

В перспективе транспорт между приёмником и учётной системой меняется:

1. Терминал по-прежнему шлёт Attendance PUSH на AdminVPS (`/iclock/`).
2. `zkteco-adms` по-прежнему принимает события устройства и фиксирует их.
3. События публикуются в очередь **Kafka**.
4. **Odoo перестаёт общаться с `zkteco-adms` напрямую**: cron pull к `/adms/outbox/fetch|ack` и `GET /adms/users` снимаются.
5. Odoo (или отдельный консьюмер перед Odoo) читает события из Kafka и кладёт их в учёт.

```mermaid
flowchart LR
  Term["SpeedFace-V5L"]
  Nginx["nginx"]
  Adms["zkteco-adms"]
  Kafka["Kafka"]
  Cons["консьюмер Odoo"]
  Staging["учёт / staging"]

  Term -->|"PUSH /iclock/*"| Nginx
  Nginx --> Adms
  Adms -->|"publish"| Kafka
  Kafka --> Cons
  Cons --> Staging
```

Что этот переход зафиксировал как намерение, без деталей реализации:

- очередь доставки — **Kafka**;
- Odoo больше не ходит на AdminVPS за Outbox;
- прямой канал Odoo → `https://45.128.204.34/adms/` выводится из эксплуатации после перехода.

Имена топиков, схема сообщений, размещение брокеров, гарантии доставки и срок перехода в этом документе не заданы. До перехода действует текущая схема с прямым pull Odoo.

## 3. Площадка

| Параметр | Значение |
|---|---|
| Хостер | AdminVPS |
| IP / DNS | `45.128.204.34` / `ekarasev.ru` / `www.ekarasev.ru` |
| OS | Ubuntu 22.04.2 LTS, ядро 5.15 |
| Часовой пояс ОС | UTC |
| Часовой пояс, который сервер отдаёт терминалу | `TimeZone=-4` (AST, Доминикана) |
| Диск | ~15 ГБ, занято ~55% |
| SSH | `ssh ekarasev-vps` |

Сервис слушает только localhost. Снаружи его публикует nginx.

## 4. Спецификация сервиса zkteco-adms

### 4.1. Процесс

| Параметр | Значение |
|---|---|
| Unit | `zkteco-adms.service` |
| Команда | `/usr/bin/python3 /usr/local/lib/zkteco-adms/server.py` |
| Пользователь | `www-data` |
| Listen | `127.0.0.1:8101` |
| Автозапуск | enabled |
| Рестарт | `on-failure`, пауза 2 с |
| Версия обработчика | `zkteco-adms/0.3` |
| Зависимости Python | только стандартная библиотека 3.10 |

Переменные unit:

- `ADMS_LISTEN_HOST=127.0.0.1`
- `ADMS_LISTEN_PORT=8101`
- `ADMS_LOG_DIR=/var/log/zkteco-adms`
- `ADMS_DATA_DIR=/var/lib/zkteco-adms`
- `ADMS_TIMEZONE=-4`

Секрет API: `/etc/zkteco-adms/api_token`, режим `640 root:www-data`. В git не кладётся.

### 4.2. Публичные URL

Nginx проксирует два префикса на `127.0.0.1:8101` и на **HTTP :80**, и на **HTTPS :443**. Для этих путей редирект `:80 → HTTPS` отключён: терминалы часто ходят по HTTP.

| URL | Кто ходит сейчас | Auth |
|---|---|---|
| `http(s)://45.128.204.34/iclock/...` | терминал | нет (протокол устройства) |
| `http(s)://ekarasev.ru/iclock/...` | терминал | нет |
| `https://45.128.204.34/adms/...` | Odoo (текущий прямой pull) | `Authorization: Bearer <token>` |

Лимит тела запроса: **16 МБ**. Таймаут прокси: 60 с. Этого хватает на JPEG события (~30–45 КБ в тестах).

SSL на IP — Let’s Encrypt shortlived, продление cron `le-ip-renew`.

После перехода на Kafka публичный `/adms/` для Odoo больше не нужен как рабочий канал. `/iclock/` для терминала остаётся.

### 4.3. Протокол терминала `/iclock/`

Handshake (устройство спрашивает настройки):

```
GET /iclock/cdata?SN=<SN>&options=all&pushver=2.4.1&...
```

Сервер отвечает текстом:

```
GET OPTION FROM: <SN>
ATTLOGStamp=0
OPERLOGStamp=0
ATTPHOTOStamp=0
ErrorDelay=30
Delay=10
TransTimes=00:00;14:05
TransInterval=1
TransFlag=TransData AttLog OpLog AttPhoto EnrollUser
TimeZone=-4
Realtime=1
Encrypt=0
ATTPHOTOBase64=0
ServerVer=2.2.14
```

Смысл ключевых полей:

- `Realtime=1` — отметка уходит сразу, без ожидания пакета.
- `TransInterval=1` — интервал передачи 1 минута, если realtime не сработал.
- `TransFlag` включает журнал, оперлог, фото события и выгрузку пользователей.
- `ATTLOGStamp=0` — сервер просит отдать журнал с начала доступного штампа.
- После смены `TransFlag` терминал лучше перезагрузить, чтобы он заново сделал handshake.

Основные вызовы устройства:

| Метод и путь | Назначение | Ответ сервера |
|---|---|---|
| `GET /iclock/cdata?options=all` | handshake | блок OPTION |
| `POST /iclock/cdata?table=ATTLOG` | отметки | `OK:<число записей>` |
| `POST /iclock/cdata?table=ATTPHOTO` или `/iclock/fdata` | фото события | `OK` |
| `POST /iclock/cdata?table=OPERLOG` / `USERINFO` | карточки пользователей | `OK` |
| `GET /iclock/getrequest?SN=` | heartbeat и команды сервера | `OK` или строки `C:<id>:...` |
| `POST /iclock/registry` | регистрация устройства | `OK` |
| `/iclock/ping` | ping | `OK` |

Формат одной строки ATTLOG (поля через TAB):

```
PIN    datetime    status    verify    workcode    reserved...
```

Пример с живого терминала:

```
12431344332222    2026-12-11 21:45:01    0    1    0    0    0    255    0    0
```

`time` — локальное время терминала. Сервер его не конвертирует.

### 4.4. Очередь Outbox / Confirmed

На каждую отметку сервер пишет JSON-файл в `/var/lib/zkteco-adms/Outbox/`.

Имя файла:

```
<UTC timestamp>_<SN>_<PIN>_<seq>.json
```

Поля punch:

| Поле | Смысл |
|---|---|
| `id` | имя файла, ключ идемпотентности |
| `sn` | серийник терминала |
| `pin` | User ID на терминале |
| `name` | ФИО из кэша `users.json`, если уже известно |
| `time` | время отметки с терминала |
| `status` | статус из ATTLOG |
| `verify` | способ проверки |
| `workcode` | workcode |
| `stamp` | штамп выгрузки устройства |
| `raw` | исходная строка |
| `received_at` | UTC момент приёма на VPS |

Фото события сохраняется отдельно в `/var/lib/zkteco-adms/photos/*.jpg`. В Outbox кладётся companion JSON с `"type": "attphoto"`, путём к файлу и размером. Сам JPEG через Outbox API как бинарник не отдаётся: потребитель получает метаданные.

Подтверждение сейчас: файл атомарно переносится в `/var/lib/zkteco-adms/Confirmed/`. Повторный ack уже подтверждённого id считается успехом.

Если `name` на момент отметки пустой, сервер ставит в очередь терминала команду:

```
C:<id>:DATA QUERY USERINFO PIN=<pin>
```

Терминал забирает её на следующем `getrequest` и присылает карточку в OPERLOG. Имя пишется в `/var/lib/zkteco-adms/users.json`.

После перехода на Kafka файловый Outbox как канал для Odoo заменяется публикацией в Kafka. Журналы jsonl на VPS могут остаться как локальный архив приёмника.

### 4.5. API потребителя `/adms/` (текущий прямой канал)

Этот API — текущий способ, которым Odoo забирает очередь. После перехода на Kafka Odoo этим API пользоваться не будет.

Все методы требуют Bearer. Без токена — `401`.

| Метод | Путь | Тело / результат |
|---|---|---|
| `POST` | `/adms/outbox/fetch` | `{"limit": 50}` → JSON-массив имён файлов, лимит 1…500 |
| `GET` | `/adms/outbox/<id>` | содержимое JSON из Outbox |
| `POST` | `/adms/outbox/ack` | `{"ids": ["..."]}` → `{"ok": true, "acked": [...], "missing": [...]}` |
| `GET` | `/adms/users` | кэш `{SN: {PIN: Name}}` |

`fetch` только читает список. Файл остаётся в Outbox, пока потребитель не сделает `ack`. Это даёт повторную доставку, если Odoo упал между fetch и записью.

### 4.6. Данные на диске

| Путь | Содержимое |
|---|---|
| `/usr/local/lib/zkteco-adms/server.py` | код приёмника |
| `/etc/systemd/system/zkteco-adms.service` | unit |
| `/etc/zkteco-adms/api_token` | Bearer-токен текущего `/adms/` API |
| `/etc/nginx/sites-available/ekarasev.ru` | прокси `/iclock/` и `/adms/` |
| `/var/lib/zkteco-adms/Outbox/` | неподтверждённые события |
| `/var/lib/zkteco-adms/Confirmed/` | подтверждённые события |
| `/var/lib/zkteco-adms/photos/` | JPEG событий |
| `/var/lib/zkteco-adms/users.json` | кэш PIN → имя по SN |
| `/var/lib/zkteco-adms/attlog.jsonl` | полный журнал отметок |
| `/var/lib/zkteco-adms/attphoto.jsonl` | журнал фото |
| `/var/log/zkteco-adms/requests.jsonl` | сырые HTTP-запросы терминала |
| `/var/log/zkteco-adms/api.jsonl` | fetch/ack потребителя |

Журналы jsonl пишутся всегда и служат архивом, даже после ack.

## 5. Дополнительный софт

Отдельный стек «биометрии / СКУД-сервера» на VPS не ставился. ZKBioTime, ZKAccess, BioTime Cloud, Docker, СУБД для этой очереди не используются.

Kafka в текущем контуре **ещё не установлена**. Её появление относится к перспективе из раздела 2.2.

### 5.1. Уже стоит на AdminVPS и обслуживает attendance

| Софт | Версия на сервере | Роль |
|---|---|---|
| Ubuntu Server | 22.04.2 LTS | ОС |
| nginx | 1.18.0 | TLS, маршрутизация `/iclock/` и `/adms/`, лимит тела 16 МБ |
| Python 3 | 3.10.12 | процесс `zkteco-adms` |
| systemd | штатный | unit, автозапуск, restart |
| OpenSSL | 3.0.2 | TLS |
| certbot | 1.21.0 | Let’s Encrypt на IP |
| git | штатный | репозиторий nginx-конфига `adminvps-nginx` в `/etc/nginx/sites-available` |

На том же nginx уже живут сайт `ekarasev.ru`, публикация релизов `/publish/` и ACME. Attendance добавлен отдельными `location`, без отдельного виртуального хоста.

### 5.2. На терминале

Дополнительный софт не нужен. В прошивке SpeedFace-V5L уже есть ADMS / Cloud Server Setting. Устройство само ходит на сервер; сервер к терминалу не подключается.

Для работы контура на терминале задаются:

- режим Cloud Server / ADMS;
- адрес сервера: `45.128.204.34` или `ekarasev.ru`;
- порт `80` (HTTP) либо HTTPS, если прошивка это умеет;
- сеть с выходом в интернет до `45.128.204.34`.

### 5.3. На стороне Odoo TEST (текущий прямой pull)

Потребитель сейчас — Odoo 19 Enterprise на `https://erp.juntoya.com`, ВМ `ssh juntoya-odoo`. Кастомные модули лежат в `/opt/odoo/custom-addons/juntonia-odoo-addons/`:

| Модуль | Роль |
|---|---|
| `juntonia_adms_attendance` | cron pull, модель `adms.punch.raw`, меню Attendance → ADMS Staging |
| `juntonia_adms_staging_ext` | колонка имени пользователя в staging |
| `juntonia_adms_terminals` | справочник терминалов (SN + модель) на карточке компании, вкладка Attendance |
| `juntonia_adms_rebrand` | служебное переименование старых `juntoya_adms*` |

Системные параметры Odoo для текущего прямого канала:

- `juntonia_adms.base_url` = `https://45.128.204.34`
- `juntonia_adms.token` = содержимое `/etc/zkteco-adms/api_token`
- `juntonia_adms.fetch_limit` = `50`

Отдельный HTTP-клиент на Odoo не ставится: модуль ходит стандартным `urllib`.

После перехода на Kafka эти параметры и cron pull к AdminVPS перестают быть рабочим каналом Odoo.

### 5.4. Что сознательно не входит в текущую поставку

- Очередь Kafka (планируется, ещё не внедрена).
- Отдельная СУБД на VPS для отметок.
- Веб-UI просмотра отметок на VPS. Просмотр — в Odoo Staging и в jsonl на сервере.
- Автосоздание `hr.attendance` из staging.
- Централизованная выгрузка пользователей из Odoo на терминал. Сейчас ФИО едет с терминала на сервер.

## 6. Процессы

### 6.1. Подключение терминала

1. Терминал получает сеть и маршрут в интернет.
2. В Cloud Server / ADMS указывается адрес AdminVPS и порт 80.
3. Устройство делает `registry`, затем `GET /iclock/cdata?options=all`.
4. Сервер отвечает блоком OPTION с `TimeZone=-4`, `Realtime=1`, `AttPhoto`.
5. Дальше терминал держит heartbeat через `GET /iclock/getrequest` примерно каждые 10 секунд (`Delay=10`).
6. SN появляется в запросах. В Odoo его можно выбрать из staging и привязать к компании на вкладке Attendance.

Проверка, что канал живой: в `requests.jsonl` идут `getrequest` с этим SN.

Этот процесс не меняется при переходе на Kafka: терминал по-прежнему работает с `/iclock/`.

### 6.2. Регистрация сотрудника на терминале

Пользователь заводится **на самом терминале**: User ID (PIN), имя, биометрия.

Рекомендация: PIN сразу делать тем же идентификатором, которым сотрудник будет искаться в учёте. После сохранения User ID на устройстве не меняется.

Когда терминал присылает OPERLOG/USERINFO, сервер кладёт пару PIN → Name в `users.json`. Следующие отметки этого PIN уже уходят в Outbox с заполненным `name`.

Локальный runbook записи отпечатка: [01-registraciya-fingerprint.md](01-registraciya-fingerprint.md).

### 6.3. Рабочий день: отметка

1. Сотрудник проходит идентификацию на терминале.
2. Терминал сразу шлёт `POST /iclock/cdata?table=ATTLOG`.
3. Сервер пишет строку в `attlog.jsonl` и JSON в `Outbox`.
4. Если включено фото события, следом приходит ATTPHOTO: JPEG на диск, companion JSON в Outbox.
5. Сервер отвечает `OK:1` / `OK`. Для терминала событие считается доставленным.
6. Если имени ещё нет, сервер ждёт следующий `getrequest` и запрашивает USERINFO.

Пока терминал без связи, отметки копятся в его локальной памяти и уходят после восстановления канала.

После перехода на Kafka шаги 1–2 и ответ терминалу сохраняются; дальнейшая доставка в учёт идёт через Kafka, а не через прямой pull Odoo.

### 6.4. Забор в Odoo (текущий прямой канал)

Cron `ADMS: pull Outbox punches` раз в минуту:

1. `POST /adms/outbox/fetch` с лимитом 50.
2. Для каждого id: если записи с таким `file_id` ещё нет — `GET /adms/outbox/<id>` и создание `adms.punch.raw`.
3. `POST /adms/outbox/ack` по успешно принятым id.
4. На VPS файлы переезжают в `Confirmed`.
5. В staging статус становится `acked`. Если файла на VPS уже нет — `error`.
6. Дополнительно Odoo читает `GET /adms/users` и дописывает пустые `user_name`.

Идемпотентность держится на уникальном `file_id` = имя файла Outbox.

Просмотр: Odoo → Attendances → **ADMS Staging** (только Settings / Administrator).

Привязка терминала к компании: карточка компании → вкладка **Attendance** → Attendance Terminals. SN можно выбрать из списка ещё не назначенных, которые уже светились в staging.

Этот процесс — временный. После перехода на Kafka Odoo перестаёт выполнять этот pull.

### 6.5. Что происходит после staging

Сейчас контур заканчивается сырой таблицей:

- PIN, имя с терминала, SN, время, status, verify, сырой JSON;
- статусы `pending` / `acked` / `error`.

Сопоставление PIN → `hr.employee` и запись check-in/check-out в Attendances — следующий прикладной шаг, его в текущем сервисе нет.

### 6.6. Целевой процесс после перехода на Kafka

1. Терминал отправляет отметку на `/iclock/`.
2. `zkteco-adms` принимает событие.
3. Событие публикуется в Kafka.
4. Консьюмер на стороне учёта читает сообщение из Kafka.
5. Odoo записывает событие в свою модель учёта.
6. Odoo не вызывает `/adms/outbox/*` и не хранит URL/token AdminVPS как рабочий канал.

Детали консьюмера, топиков и порядка cutover будут заданы отдельной постановкой на переход.

### 6.7. Эксплуатация

Проверка здоровья на VPS:

```bash
ssh ekarasev-vps
systemctl is-active nginx zkteco-adms
ss -tlnp | grep 8101
curl -sS -o /dev/null -w "%{http_code}\n" "http://127.0.0.1/iclock/ping?SN=HEALTH"
# без токена API должен ответить 401
curl -sk -o /dev/null -w "%{http_code}\n" "https://127.0.0.1/adms/users"
```

Типовые симптомы:

| Симптом | Куда смотреть |
|---|---|
| Терминал не достучался | сеть объекта, Cloud Server address/port, `requests.jsonl` |
| Handshake прошёл, отметок нет | локальный журнал терминала, `attlog.jsonl` |
| Отметки есть, в Odoo пусто | `Outbox/`, `api.jsonl`, cron Odoo, параметры URL/token |
| Имя пустое | `users.json`, пришёл ли OPERLOG после QUERY USERINFO |
| Фото нет | handshake должен содержать `AttPhoto`; каталог `photos/` |

Рестарт приёмника: `systemctl restart zkteco-adms`. Конфиг nginx после правки: `nginx -t && systemctl reload nginx`, затем commit в `adminvps-nginx`.

Токен Odoo и файл `/etc/zkteco-adms/api_token` должны совпадать, пока действует прямой pull. Ротация: новый токен на VPS, то же значение в `juntonia_adms.token`. Токен читается с диска на каждый запрос API.

## 7. Снимок на 24 Декабря 2026

Сервис на VPS запущен с 12 Декабря и слушает `8101`. Локальные проверки на дату сверки: `/iclock/ping` → 200, `/adms/users` без токена → 401.

Последний контакт терминала `SYZ8251800690` — **12 Декабря 2026, 01:48 UTC** (`getrequest`). Последний pull Odoo в `api.jsonl` — **12 Декабря 2026, 01:18 UTC**.

Накоплено за тестовую сессию 11–12 Декабря:

- 17 строк ATTLOG;
- 11 фото;
- 10 файлов в Confirmed;
- 18 файлов всё ещё в Outbox (7 отметок и 11 фото), они ждут следующего успешного pull;
- в кэше пользователей 4 PIN терминала `SYZ8251800690`.

Чтобы текущий контур снова стал операционным, терминал должен снова выйти на `/iclock/`, а Odoo — снова забирать `/adms/outbox/`, пока не выполнен переход на Kafka.
