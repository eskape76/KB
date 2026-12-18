# Client Bridge — мост connectorapi → клиент 1С

Cursor отправляет **массив шагов** (`command`) и **код OOP-модулей** через POST `/execquery`. Работает **только где подключено расширение Коннектор** (`conf_connector`).

**Коллекция прикладных действий** (найти + открыть форму и др.): [client-bridge-actions.md](./client-bridge-actions.md).

**Запуск EPF через CLI на Ubuntu VM** (агент / QA без ручного `open`): [client-bridge-zapusk-cli.md](./client-bridge-zapusk-cli.md). Общий `/Execute` тонкого клиента: [1c-tonkiy-klient-cli-ubuntu-vm.md](../1c-tonkiy-klient-cli-ubuntu-vm.md).

См. также: [connectorapi-execquery.md](../connectorapi-execquery.md), [connectorapi-endpoints.md](../connectorapi-endpoints.md).

---

## Зачем

| Без моста | С мостом |
|-----------|----------|
| `executeCode` только на сервере HTTP-сессии | Серверные **и клиентские** шаги на **рабочем месте пользователя** |
| Нельзя `ОткрытьФорму` из connectorapi | EPF на клиенте выполняет `command[]` по очереди |

Минимальное внедрение в конфигурацию базы: **нет** общих модулей в `conf_boxes` — только Коннектор + внешняя обработка.

---

## Быстрый старт

### 1. Собрать EPF (один раз или после правок)

Скрипт **`build_epf.sh`** — подробно в разделе [Сборка EPF (`build_epf.sh`)](#сборка-epf-build_epfsh).

На Ubuntu VM (Parallels), с Mac:

```bash
ssh ubuntu 'bash /media/psf/Home/Documents/cursor/clientbridge/build_epf.sh'
```

Артефакт на Mac: `~/Documents/cursor/clientbridge/ClientBridge.epf`.

### 2. Открыть обработку

**Предпочтительно для агента / QA на VM** — тонкий клиент + `/Execute` (без ручных кликов):

→ пошагово: [client-bridge-zapusk-cli.md](./client-bridge-zapusk-cli.md).

Вручную на Mac (база уже открыта в тонком клиенте), **один экземпляр** формы:

```bash
open ~/Documents/cursor/clientbridge/ClientBridge.epf
```

Или в 1С: **Файл → Открыть** → тот же `.epf`.

На форме: журнал команд, опрос ФЗ раз в 1 с, в заголовке — **версия** (`1.0.N.YYMMDD`). История: `~/Documents/cursor/clientbridge/VERSION`, `CHANGELOG.md`. При закрытии — вопрос «Закрыть форму, вы уверены?» (по умолчанию **Нет**).

### 3. Отправить команду с Mac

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

---

## Как устроен `command[]`

Массив шагов выполняется **последовательно** в EPF:

| Поле | Значение |
|------|----------|
| `Класс` | **Обязательно.** Имя участка (как метод 1С): буквы, цифры, без пробелов |
| `Контекст` | `"Сервер"` или `"Клиент"` |
| `Код` | Строка BSL, `Выполнить(Код)` |
| `ИдШага` | Идентификатор для ответа HTTP |

Журнал EPF: `Выполняется ПоискДокумента (12 строк)` → `… — 45 мс`. В `result.Шаги`: `Класс`, `ДлительностьМс`, `СтрокКода`.

Между шагами — общая **`Переменные`** (структура):

- серверный шаг пишет `Переменные.Вставить("Ключ", Значение)`;
- клиентский читает `Переменные.Ключ` / `Переменные.Свойство("Ключ")`.

Типовой паттерн **два куска кода**: сервер (запрос → ссылка) + клиент (`ОткрытьФорму`) — см. [client-bridge-actions.md §1](./client-bridge-actions.md#1-найти-объект-и-открыть-форму).

---

## Компоненты

| Компонент | Путь |
|-----------|------|
| Dispatch | `v8_SelfStorage_Acc/scripts/code/clientbridge/connector_dispatch.bsl` |
| OOP wait / result | `oop_module_wait.bsl`, `oop_module_result.bsl` |
| Сборка JSON | `scripts/prepare_clientbridge_json.py` |
| HTTP-клиент | `scripts/connectorapi_1c.py` (`json`, `json-file`) |
| EPF исходники | `~/Documents/cursor/clientbridge/` |
| **Сборка EPF** | `~/Documents/cursor/clientbridge/build_epf.sh` → [ниже](#сборка-epf-build_epfsh) |
| Примеры JSON | `v8_SelfStorage_Acc/team/projects/client-bridge/examples/` |
| E2E без GUI | `scripts/run_clientbridge_e2e.sh` (simulate EPF) |

---

## Цепочка выполнения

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

## Ограничения

- EPF пользователь открывает **вручную**; без формы HTTP зависнет в ожидании.
- Один активный wait-ФЗ на базу (409 `busy`, если уже есть).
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

1. Правки в `~/Documents/cursor/clientbridge/` (форма, `VERSION`, `ClientBridge.xml`).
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
