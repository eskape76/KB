---
title: Client Bridge — мост connectorapi → клиент 1С
visibility: private
---

# Client Bridge — мост connectorapi → клиент 1С

Обработка **ClientBridge.epf** выполняет **массив шагов** (`command[]`) на сервере и клиенте того рабочего места, где она открыта. Два режима доставки команд:

| Режим | Как приходит команда | Что нужно в базе |
|-------|----------------------|------------------|
| **Локальный** | Cursor → POST `/execquery` в саму базу (код OOP-модулей в JSON) | расширение Коннектор (`conf_connector`, модуль `ООП`) |
| **Reverse remote** | обработка сама опрашивает Коннектор DevOps (исходящий HTTP с клиента), Cursor ставит команды на DevOps | ничего — только открытая обработка; входящий доступ к базе не нужен |

Локальный режим включается, только если в базе есть модуль `ООП`; reverse remote — в любой базе (тонкий и толстый клиент; в веб-клиенте нет клиентского `HTTPСоединение`).

**Коллекция прикладных действий** (найти + открыть форму и др.): [client-bridge-actions.md](./client-bridge-actions.md).

**Запуск EPF через CLI на Ubuntu VM** (агент / QA без ручного `open`): [client-bridge-zapusk-cli.md](./client-bridge-zapusk-cli.md). Общий `/Execute` тонкого клиента: [1c-tonkiy-klient-cli-ubuntu-vm.md](../1c-tonkiy-klient-cli-ubuntu-vm.md).

**Reverse remote подробно** (проект `clientbridge` в БЗ): ТЗ `projects/clientbridge/docs/tz-reverse-remote.md`, реализация и чек-лист `projects/clientbridge/docs/reverse-remote-realizaciya.md`, исходники и структура — `projects/clientbridge/README.md`.

См. также: [connectorapi-execquery.md](../connectorapi-execquery.md), [connectorapi-endpoints.md](../connectorapi-endpoints.md).

---

## Зачем

| Без моста | С мостом |
|-----------|----------|
| `executeCode` только на сервере HTTP-сессии | Серверные **и клиентские** шаги на **рабочем месте пользователя** |
| Нельзя `ОткрытьФорму` из connectorapi | EPF на клиенте выполняет `command[]` по очереди |
| Нет доступа к базе без входящего HTTP | Reverse remote: база сама забирает команды с DevOps |

Минимальное внедрение в конфигурацию базы: **нет** общих модулей в `conf_boxes` — только Коннектор + внешняя обработка (локальный режим) или вообще только обработка (reverse remote).

---

## Быстрый старт

### 1. Собрать EPF (один раз или после правок)

Скрипт **`build_epf.sh`** — подробно в разделе [Сборка EPF (`build_epf.sh`)](#сборка-epf-build_epfsh).

На Ubuntu VM (Parallels), с Mac:

```bash
ssh ubuntu 'bash /media/psf/Home/Documents/cursor/clientbridge/build_epf.sh'
```

Артефакт на Mac: `~/Documents/cursor/clientbridge/ClientBridge.epf`. Копии выпусков — Яндекс Диск, `Загрузки/ClientBridge_<версия>.epf`.

### 2. Открыть обработку

**Предпочтительно для агента / QA на VM** — тонкий клиент + `/Execute` (без ручных кликов):

→ пошагово: [client-bridge-zapusk-cli.md](./client-bridge-zapusk-cli.md).

Вручную на Mac (база уже открыта в тонком клиенте), **один экземпляр** формы:

```bash
open ~/Documents/cursor/clientbridge/ClientBridge.epf
```

Или в 1С: **Файл → Открыть** → тот же `.epf`.

На форме: журнал команд (**не более 10 000 строк** — новые снизу, старые срезаются сверху), флаг reverse remote (включён при открытии) и статус Connected/Disconnected, в заголовке — **версия** (`1.1.N.YYMMDD`). История: `~/Documents/cursor/clientbridge/VERSION`, `CHANGELOG.md`. При закрытии — вопрос «Закрыть форму, вы уверены?» (по умолчанию **Нет**). Второй экземпляр формы не открывается.

### 3. Отправить команду с Mac — локальный режим

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc

# Проверка без UI (только jsonDocument)
python3 scripts/prepare_clientbridge_json.py scripts/code/clientbridge/examples/json_document_smoke.json \
  | python3 scripts/connectorapi_1c.py --profile selfstorage_vm json /dev/stdin

# Реальный мост (нужна открытая EPF)
python3 scripts/prepare_clientbridge_json.py team/projects/client-bridge/examples/ping_server.json \
  | python3 scripts/connectorapi_1c.py --profile selfstorage_vm json /dev/stdin
```

Профиль `selfstorage_vm` → `http://10.211.55.4/v8_SelfStorage_Attached/hs/connectorapi/execquery`.

### 3а. Отправить команду с Mac — reverse remote

```bash
cd ~/Documents/Cursor/clientbridge/devops_setup
python3 rr_call.py online                                       # живые экземпляры: baseId, база, пользователь, lastSeen
python3 rr_call.py send <baseId> /tmp/code.bsl Сервер 300 "заголовок"
```

`rr_call.py` ставит команду `/send`, ждёт ответ в `/results` и гасит его `/confirmResults`. Токен оператора — `~/.config/clientbridge/operator_token` (600), в репозитории и файлах не хранить. Подробнее — [Reverse remote](#reverse-remote-через-devops).

### 4. Прочитать ответ

HTTP ждёт до завершения (без таймаута). В `response`:

```json
{
  "ИдЗадачи": "uuid",
  "result": {
    "Успех": true,
    "Шаги": [ { "Класс": "ПоискДокумента", "ИдШага": "...", "Контекст": "...", "Успех": true, "ДлительностьМс": 45, "СтрокКода": 12, "Ошибка": "" } ],
    "ДлительностьМс": 120
  },
  "meta": { }
}
```

В reverse remote тот же `result` (плюс `Переменные`) приходит в `/results` → `[ { resultId, commandId, baseId, instanceId, receivedAt, result } ]`.

---

## Как устроен `command[]`

Массив шагов выполняется **последовательно** в EPF:

| Поле | Значение |
|------|----------|
| `Класс` | **Обязательно.** Имя участка (как метод 1С): буквы, цифры, без пробелов |
| `Контекст` | `"Сервер"` или `"Клиент"` (по умолчанию сервер) |
| `Код` | Строка BSL, `Выполнить(Код)` |
| `ИдШага` | Идентификатор для ответа HTTP (необязательно) |

Журнал EPF: `Выполняется ПоискДокумента (12 строк)` → `… — 45 мс`. В `result.Шаги`: `Класс`, `ДлительностьМс`, `СтрокКода`.

Между шагами — общая **`Переменные`** (структура):

- серверный шаг пишет `Переменные.Вставить("Ключ", Значение)`;
- клиентский читает `Переменные.Ключ` / `Переменные.Свойство("Ключ")`.

Типовой паттерн **два куска кода**: сервер (запрос → ссылка) + клиент (`ОткрытьФорму`) — см. [client-bridge-actions.md §1](./client-bridge-actions.md#1-найти-объект-и-открыть-форму).

---

## Компоненты

| Компонент | Путь |
|-----------|------|
| Dispatch (локальный) | `v8_SelfStorage_Acc/scripts/code/clientbridge/connector_dispatch.bsl` |
| OOP wait / result (локальный) | `oop_module_wait.bsl`, `oop_module_result.bsl` |
| Сборка JSON | `scripts/prepare_clientbridge_json.py` |
| HTTP-клиент | `scripts/connectorapi_1c.py` (`json`, `json-file`, `code-file`) |
| EPF исходники | `~/Documents/cursor/clientbridge/` |
| **Сборка EPF** | `~/Documents/cursor/clientbridge/build_epf.sh` → [ниже](#сборка-epf-build_epfsh) |
| Расширение DevOps (reverse) | `~/Documents/cursor/clientbridge/devops_extension/ReverseRemote` (+ `build_cfe.sh`) |
| Настройка DevOps (reverse) | `~/Documents/cursor/clientbridge/devops_setup/` (`install_extension.bsl`, `setup_entities.bsl`) |
| Инициатор (reverse) | `~/Documents/cursor/clientbridge/devops_setup/rr_call.py` |
| Примеры JSON | `v8_SelfStorage_Acc/team/projects/client-bridge/examples/` |
| E2E без GUI | `scripts/run_clientbridge_e2e.sh` (simulate EPF) |

---

## Цепочка выполнения (локальный режим)

```
Cursor → POST { executeCode, command[], clientBridge.modules }
      → connectorapi: ООП.ФоновоеЗадание (wait), CMD в СообщениеПользователю
      → EPF (опрос 1 с): выполнить command[], result-ФЗ
      → HTTP poll: ClientBridge:RESULT:{ИдЗадачи}: → response
```

### JSON

```json
{
  "executeCode": "__DISPATCH__",
  "command": [ ... ],
  "clientBridge": {
    "modules": {
      "ClientBridge": "<wait BSL>",
      "ClientBridgeResult": "<result BSL>"
    }
  },
  "meta": { }
}
```

`prepare_clientbridge_json.py` подставляет `__DISPATCH__` и модули из `scripts/code/clientbridge/`.

### Ключи фоновых заданий

| ФЗ | Ключ | Наименование |
|----|------|--------------|
| Ожидание | `ИдЗадачи` (UUID) | `ClientBridge` |
| Результат | **отдельный UUID** | `ClientBridgeResult` |

Result ищется по префиксу сообщения `ClientBridge:RESULT:{ИдЗадачи}:`, не по ключу wait.

---

## Reverse remote (через DevOps)

Брокер — Коннектор DevOps: `http://office.profaliance.ru/devops/hs/reverseremote/<метод>` (HTTP-сервис расширения `ReverseRemote` 1.1.2 → `КоннекторAPI.ВыполнитьМетод` → правила `ClientBridge api /<метод>`).

| Метод | Кто вызывает | Что делает |
|-------|--------------|------------|
| `/ping` | обработка, раз в 60 с (5 с в течение 10 мин после команды) | обновляет «аэростат» экземпляра, отвечает `pending` |
| `/command` | обработка при `pending > 0` | самая ранняя ждущая команда базы |
| `/result` | обработка | гасит команду, ставит ответ для инициатора |
| `/send` | инициатор (`ClientBridge.Operator`) | ставит команду базе группы `ClientBridge.Bases` |
| `/results`, `/confirmResults` | инициатор | забрать ответы / погасить по `Packages[].id` |
| `/online` | инициатор | живые экземпляры по аэростатам |

Устройство (v0.5, 2026-12-21):

- команды и ответы живут **в памяти DevOps** — в фоновых заданиях `ООП.ФоновоеЗадание`, полезная нагрузка в сообщении задания (код — `devops_extension/ReverseRemote/CommonModules/ReverseRemote`, области «Держатель» и «ФоновыеЗадания»); пакеты не создаются; перезапуск DevOps теряет ждущие команды и незабранные ответы (принято);
- сессии правил **не сохраняются** — последний шаг каждого правила `InterruptSession`, ошибки модуля тоже без сохранения (сценарий — `devops_setup/setup_entities.bsl`, грабли — `projects/clientbridge/docs/reverse-remote-realizaciya.md` §6);
- срок жизни: команда `commandTtlMinutes` = 10 (или `ttlMinutes` из `/send`), ответ `resultTtlMinutes` = 10, аэростат `aerostatTtlSec` = 180 (+ `expectedMinutes` долгой команды);
- очередь базы — параметр группы `ClientBridge.Bases` → `maxPendingCommands` (нет параметра — **5**). Переполнение: `/send` → `code = 500`, «Command queue is full …»; инициатор повторяет через 60 с, не более 10 раз (`send()` в `devops_setup/rr_call.py`; заголовок `token` регистрозависим — нужен `http.client`, не `urllib`). Ответы не ограничены;
- порядок выдачи — по дате запуска задания; команда выполняется ровно один раз; цикл send → result ≈ 1 с при активной обработке.

---

## Ограничения

- EPF пользователь открывает **вручную** (или `/Execute` на VM); без формы команда не выполнится: локально HTTP зависнет в ожидании, в reverse remote команда истечёт через TTL.
- Локальный режим: один активный wait-ФЗ на базу (409 `busy`, если уже есть).
- Reverse remote: не более `maxPendingCommands` ждущих команд на базу; базу нужно зарегистрировать участником группы `ClientBridge.Bases` (токен = `baseId`).
- Только `СообщениеПользователю` как транспорт (без регистров).
- Ошибки форм расширений (Боксы и т.д.) — не ошибка моста.

---

## Сборка EPF (`build_epf.sh`)

Пакетная сборка **ClientBridge.epf** из XML-выгрузки через **1cv8 DESIGNER** на Ubuntu VM (платформа **8.3.27.2074** arm64).

### Где лежит скрипт

| Среда | Путь |
|-------|------|
| Mac (исходник) | `~/Documents/cursor/clientbridge/build_epf.sh` |
| Ubuntu VM (shared Parallels) | `/media/psf/Home/Documents/cursor/clientbridge/build_epf.sh` |

Репозиторий проекта 1С **не** содержит этот скрипт — только каталог `~/Documents/cursor/clientbridge/`.

### Запуск

С Mac (алиас `ubuntu` → `~/.ssh/config`, см. [lokalnaya-virtualka.md](../lokalnaya-virtualka.md)):

```bash
ssh ubuntu 'bash /media/psf/Home/Documents/cursor/clientbridge/build_epf.sh'
```

С параметрами (каталог исходников XML, путь к `.epf`):

```bash
ssh ubuntu 'bash /media/psf/Home/Documents/cursor/clientbridge/build_epf.sh \
  /media/psf/Home/Documents/cursor/clientbridge \
  /media/psf/Home/Documents/cursor/clientbridge/ClientBridge.epf'
```

На VM напрямую (если уже в SSH-сессии):

```bash
bash /media/psf/Home/Documents/cursor/clientbridge/build_epf.sh
```

Расширение DevOps собирается аналогично: `ssh ubuntu 'bash /media/psf/Home/Documents/cursor/clientbridge/devops_extension/build_cfe.sh'`.

### Что делает

1. Проверяет `1cv8` по пути `/opt/1cv8/arm64/8.3.27.2074/1cv8`.
2. Берёт корневой XML **`ClientBridge.xml`** (не каталог целиком).
3. Выставляет **`DISPLAY=:0`** (нужен работающий X на VM; `xvfb-run` на этой ВМ обычно не требуется).
4. Вызывает:
   ```text
   1cv8 DESIGNER /DisableStartupDialogs \
     /LoadExternalDataProcessorOrReportFromFiles <ClientBridge.xml> <ClientBridge.epf>
   ```
5. Печатает `Built: …` и `ls -la` результата.

### После правок исходников EPF

1. Правки в `~/Documents/cursor/clientbridge/` (форма, `VERSION`, `CHANGELOG.md`, `ВерсияОбработки()`).
2. Запуск `build_epf.sh` на VM.
3. На Mac переоткрыть: `open ~/Documents/cursor/clientbridge/ClientBridge.epf`.

### Типичные сбои

| Ошибка | Решение |
|--------|---------|
| `Unable to initialize GTK+` | Задать `DISPLAY=:0` (скрипт делает сам); убедиться, что на VM есть X-сессия. |
| `The class ID … is invalid` | В `ClientBridge.xml` ClassId внешней обработки: `c3831ec8-d8d5-4f93-8a22-f9bfae07327f`. |
| `directory path. A file path is expected` | Первый аргумент загрузки — файл **`ClientBridge.xml`**, не папка. |

---

## Связанные файлы в репозитории

- `v8_SelfStorage_Acc/team/projects/client-bridge/REQUIREMENTS.md`
- `.cursor/rules` — e1cib, knowledgebase (чтение)
