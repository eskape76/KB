---
title: Client Bridge — исходники внешней обработки
visibility: private
---

# Client Bridge — исходники внешней обработки

Мост для DevOps: выполнить код 1С **на сервере и клиенте** открытой обработки ClientBridge — с формами, UI и в контексте рабочего места пользователя.

Два режима:

| Режим | Кто инициирует | Что нужно в базе | Транспорт |
|-------|----------------|------------------|-----------|
| **Локальный** (connectorapi) | DevOps → POST `/execquery` в саму базу | расширение Коннектор (модуль `ООП`) | фоновые задания базы, `СообщениеПользователю` |
| **Reverse remote** (через DevOps) | обработка сама ходит на DevOps (исходящий HTTP с клиента) | ничего, только открытая обработка | Коннектор DevOps + расширение `ReverseRemote`, команды и ответы в памяти DevOps |

Локальный режим включается, только если в базе есть модуль `ООП`. Reverse remote работает в любой базе, где обработку открыли в тонком или толстом клиенте; веб-клиент не поддерживается: в нём нет клиентского `HTTPСоединение`.

## Версии

Маска: `1.<линейка>.<N>.<YYMMDD>` — см. `VERSION`, `CHANGELOG.md`. Текущая обработка — **1.1.4.261228**, расширение DevOps `ReverseRemote` — **1.1.4.261228**.

Версия обработки — функция `ВерсияОбработки()` в `ClientBridge/Forms/Форма/Ext/Form/Module.bsl`, выводится в заголовке формы и уходит в пинге (`version`).

Журнал формы хранит не более 10 000 строк: новые строки добавляются снизу, лишние срезаются сверху (`МаксимумСтрокЖурнала()`).

## Структура

```
clientbridge/
  ClientBridge/                 — EPF (форма, журнал, reverse remote)
  ClientBridge.xml              — корень выгрузки EPF
  ClientBridge.epf              — собранная обработка
  build_epf.sh                  — сборка EPF на Ubuntu VM
  oop_modules/
    ClientBridge.bsl            — локальный режим: модуль ожидания
    ClientBridgeResult.bsl      — локальный режим: модуль результата
    ClientBridgePing.bsl        — DevOps: аэростат экземпляра (устаревший, до версии 1.1.3)
    ClientBridgeHolder.bsl      — DevOps: держатель команды/ответа в памяти (эталон текста из ReverseRemote)
  devops_extension/
    ReverseRemote/              — расширение DevOps: HTTP-сервис reverseremote → правила Коннектора, общий модуль ReverseRemote, роль
    ReverseRemote.cfe
    build_cfe.sh                — сборка CFE на Ubuntu VM
  devops_setup/
    install_extension.bsl       — установка/обновление расширения через connectorapi DevOps
    setup_entities.bsl          — участники, группа ClientBridge.Bases, 7 правил ClientBridge api /…
    cleanup_v1_packages_sessions.bsl — очистка пакетов и сессий v1 (выполнена 2026-12-21)
    rr_call.py                  — инициатор: online | send <baseId> <code.bsl> …
    rr_test_first10.py          — пример команды «первые 10 физлиц»
```

Скрипты DevOps для локального режима: `v8_SelfStorage_Acc/scripts/code/clientbridge/`.

## Reverse remote

По умолчанию обработка молчит: автообновление выключено, обмен с DevOps идёт по кнопке **Обновить**. Кнопка сначала шлёт `/ping`, при `pending > 0` забирает команды `/command`, выполняет `command[]` и возвращает ответ `/result`. Если включить автообновление, кнопка недоступна и обработка пингует `http://office.profaliance.ru/devops/hs/reverseremote/ping` раз в 60 с (5 с в течение 10 минут после команды). Инициатор (DevOps, участник `ClientBridge.Operator`) ставит команды `/send`, забирает ответы `/results` и гасит их `/confirmResults`, список живых экземпляров — `/online`.

Пинги DevOps сохраняет в стандартном хранилище общих настроек: объект `ClientBridgePing`, ключ `БазаId:ИнстансId`, пользователь `ClientBridge`. Одна запись на экземпляр, срок жизни по умолчанию 180 секунд; просроченные записи удаляются при запросе `/online`. Фоновые задания для пингов не создаются.

На DevOps команды и ответы живут **в памяти**, в фоновых заданиях `ООП.ФоновоеЗадание`, по 60 минут; пакеты не создаются, сессии правил не сохраняются (последний шаг каждого правила — `InterruptSession`). Очередь базы ограничена параметром группы `ClientBridge.Bases` → `maxPendingCommands` (нет параметра — 5); при заполненной очереди `/send` сразу отвечает `code = 500`, «Command queue is full …».

```bash
cd ~/Documents/Cursor/clientbridge/devops_setup
python3 rr_call.py online
python3 rr_call.py send <baseId> /tmp/code.bsl Сервер 3600 "заголовок"
```

Токен оператора — `~/.config/clientbridge/operator_token` (права 600), в репозиторий не класть.

Документация в БЗ (проект `clientbridge`):

- `projects/clientbridge/docs/tz-reverse-remote.md` — ТЗ (v0.3, разделы 12–13 — v0.5, раздел 14 — ручной режим 2026-12-28);
- `projects/clientbridge/docs/reverse-remote-realizaciya.md` — как реализовано, сущности DevOps, грабли, чек-лист.

## Локальный режим: ООП.ФоновоеЗадание — структура Объект

Стартер (`conf_connector/CommonModules/ООП`):

```bsl
МодульФоновогоЗадания = Объект.БиблиотекаКлассов.Модули.<ИмяМодуля>;
Выполнить(МодульФоновогоЗадания);
```

| Поле | Пример | Назначение |
|------|--------|------------|
| `МодульФоновогоЗадания` | `"ClientBridge"` | Имя ключа в `Модули` |
| `БиблиотекаКлассов.Модули.ClientBridge` | строка BSL | Тело модуля ожидания |
| `ТекстКомандJSON` | … | Payload для wait-модуля |
| `ИдЗадачи`, `ТекстРезультата` | … | Для result-модуля |

Старт:

```bsl
ФоновыеЗадания.Выполнить("ООП.ФоновоеЗадание", Параметры, ИдЗадачи, "ClientBridge");
```

## Локальный режим: JSON запроса

```json
{
  "executeCode": "... connector_dispatch.bsl ...",
  "command": [ { "Класс": "Пинг", "Контекст": "Сервер", "Код": "..." } ],
  "clientBridge": {
    "modules": {
      "ClientBridge": "... oop_module_wait ...",
      "ClientBridgeResult": "... oop_module_result ..."
    }
  }
}
```

Сборка JSON:

```bash
python3 scripts/prepare_clientbridge_json.py team/projects/client-bridge/examples/ping_server.json \
  | python3 scripts/connectorapi_1c.py --profile selfstorage_vm json /dev/stdin
```

EPF для result-ФЗ использует тот же код, что `oop_modules/ClientBridgeResult.bsl` (функция `КодМодуляРезультатаООП` в форме).

## Сборка

```bash
ssh ubuntu 'bash /media/psf/Home/Documents/cursor/clientbridge/build_epf.sh'
ssh ubuntu 'bash /media/psf/Home/Documents/cursor/clientbridge/devops_extension/build_cfe.sh'
```

На VM нужен `DISPLAY=:0` (скрипт выставляет сам). ClassId в `ClientBridge.xml`: `c3831ec8-d8d5-4f93-8a22-f9bfae07327f`.

Расширение на DevOps ставится скриптом `devops_setup/install_extension.bsl` (подставить `%CFE_BASE64%`) через `connectorapi_1c.py --profile devops code-file`, затем `setup_entities.bsl` (подставить `%OPERATOR_TOKEN%`; без `%BASE_*%` участник базы не трогается).

## E2E без GUI (локальный режим)

```bash
bash scripts/run_clientbridge_e2e.sh
```

Документация моста: `global/docs/connectorapi/client-bridge.md` (БЗ).
