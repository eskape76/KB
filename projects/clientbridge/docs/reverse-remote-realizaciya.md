---
title: 'Client Bridge — Reverse Remote: как реализовано (v0.5, декабрь 2026)'
tags:
- clientbridge
- connector
- devops
- reverse-remote
- runbook
- docs
visibility: private
---

# Client Bridge — Reverse Remote: как реализовано (v0.5, декабрь 2026)

Обратный канал: обработка ClientBridge в любой базе пингует DevOps-Коннектор, забирает команды и возвращает ответы. Инициатор команд — агент Cursor (участник `ClientBridge.Operator`). ТЗ: `projects/clientbridge/docs/tz-reverse-remote.md` (v0.3 + разделы 12 и 13). Этот документ — что реально работает.

Проверено 2026-12-20: ЗУП ХХ (`hhhrm_31_karasev`, Ubuntu VM) получила через DevOps команду «первые 10 физлиц» и вернула ответ.

Проверено 2026-12-21 (v0.5): ControlCenter (`ClientBridge.v83_ControlCenter_EKarasev`) — цикл send → result ≈ 1 с в активном режиме, команда выполняется ровно один раз; лимит очереди (6-я команда отклонена), порядок выдачи, сообщения заданий до 20 МБ (запись+чтение 3,6 с). Сессии и пакеты больше не создаются.

---

## 1. Где что лежит

| Что | Где |
|-----|-----|
| Расширение DevOps (XML) | `~/Documents/Cursor/clientbridge/devops_extension/ReverseRemote/` |
| Сборка `.cfe` на VM | `clientbridge/devops_extension/build_cfe.sh` → `ReverseRemote.cfe` |
| Скрипты DevOps (connectorapi executeCode) | `clientbridge/devops_setup/`: `install_extension.bsl` (плейсхолдер `%CFE_BASE64%`), `check_extension.bsl`, `grant_role.bsl`, `setup_entities.bsl` (плейсхолдеры токенов; без `%BASE_*%` обновляет только Operator, группу и правила), `cleanup_v1_packages_sessions.bsl` (очистка v1, выполнена 2026-12-21), `recon_*.bsl`, `zup_base_id.bsl` |
| Инициатор | `clientbridge/devops_setup/rr_call.py` (`online` / `send <baseId> <code.bsl> [Сервер\|Клиент] [ждать_сек] [title]`), тест `rr_test_first10.py [ждать_сек] [версия_CB]` |
| Обработка | `clientbridge/ClientBridge/…` → `ClientBridge.epf` (`build_epf.sh`), версия в `VERSION` / `CHANGELOG.md` |
| Текстовые модули ООП | `clientbridge/oop_modules/ClientBridgePing.bsl` (аэростат), `ClientBridgeHolder.bsl` (держатель команд и ответов) — синхронизировать с `КодМодуляАэростата()` / `КодМодуляДержателя()` в модуле расширения |
| Запуск CB в ЗУП ХХ на VM | `clientbridge/launch_zup_vm.sh` (учётка из vrd) |
| Токен Operator | `~/.config/clientbridge/operator_token` (600), вне git |

---

## 2. Расширение `ReverseRemote` на DevOps

Установлено в `http://office.profaliance.ru/devops`, версия **1.1.2.261221**, безопасный режим выкл.

| Объект | Суть |
|--------|------|
| HTTP-сервис `ReverseRemote` | корень `reverseremote`, шаблон `/*`, POST → `apiPOST`: `Вычислить("КоннекторAPI")` → `СформироватьОтветМетода(ВыполнитьМетод(Запрос, "POST"))`. Маршрутизация — правилами по `RelativeURL` |
| Общий модуль `ReverseRemote` (сервер) | `aerostat`, `pingResponse`, `commandResponse`, `resultResponse`, `sendResponse`, `resultsResponse`, `confirmResultsResponse`, `online`; сигнатура `(СтруктураСессии, СтрокаСценария)`; вызываются из правил через executeCode. Исключения перехватываются внутри → `code = 500` + `ПрерватьСессию = "БезСохранения"` |
| Роль `ReverseRemoteПользовательВебСервиса` | только `Use` на `HTTPService.ReverseRemote.URLTemplate.API.Method.POST`. Назначена тем, у кого есть роль Коннектора `ПользовательВебСервиса`: `e.karasev`, `jobDataTransfer`, `testClient` |
| Язык `Русский` (заимствован) | **свой** uuid, `KeepMappingToExtendedConfigurationObjectsByIDs=false` |

Коннектор не изменялся. Из executeCode Коннектора модуль `ReverseRemote` виден напрямую; из модуля расширения Коннектор вызывается поздним связыванием `Вычислить("Коннектор")`.

### Фоновые задания (всё — `ООП.ФоновоеЗадание`, память DevOps)

| Задание | Наименование / ключ | Сообщение | Живёт |
|---------|-----------------------|-----------|-------|
| Аэростат (модуль `ClientBridgePing`) | `ClientBridgePing:<baseId>:<instanceId>` / случайный | `ClientBridge:PING:<состояние>` | `aerostatTtlSec` (180) + `expectedMinutes` для долгой команды |
| Команда (модуль `ClientBridgeHolder`) | `ClientBridgeCmd:<baseId>:<commandId>` / `commandId` | `ClientBridge:CMD:<json>` | `ttlMinutes` или `commandTtlMinutes` (10) |
| Ответ (модуль `ClientBridgeHolder`) | `ClientBridgeRes:<baseId>:<commandId>:<resultId>` / `resultId` | `ClientBridge:RES:<json>` | `resultTtlMinutes` (10) |

- Аэростат: каждый пинг читает состояние старого задания, сливает с телом пинга, запускает новое, отменяет старые. `/online` читает сообщения без удаления.
- Очередь базы (`КомандыВОчереди`) = активные задания команд базы **без** активного задания ответа с тем же `commandId`. Используют `/ping` (`pending`), `/command`, лимит `/send`.
- Порядок `/command` и `/results`: дата запуска задания, затем `createdMs` из сообщения. `/command` один раз за запрос ждёт до 2 с, если сообщение свежего задания ещё не написано.
- `/result` отменяет задание команды без ожидания (повторную выдачу исключает задание ответа). `/confirmResults` отменяет задания ответов и ждёт завершения до 5 с (≈ 3 с на ответ). Отмена доступна только по префиксу своей базы (`/result`) или `ClientBridgeRes:` (`/confirmResults`).
- Лимит очереди: параметр группы `ClientBridge.Bases` → `maxPendingCommands`, нет параметра — 5 (в группе параметр не заведён).
- Перезапуск DevOps — все команды и незабранные ответы пропадают (принято владельцем).

---

## 3. Сущности DevOps (создаёт `setup_entities.bsl`, идемпотентно)

| Сущность | Значение |
|----------|----------|
| Участник `ClientBridge.Operator` | токен из `~/.config/clientbridge/operator_token`; параметр `sessionStorage = \\icpm-fs01.profaliance.ru\Connector\v8_DevOps\sessionStorage` (нужен шагу загрузки тела) |
| Группа `ClientBridge.Bases` | участники-базы (на 2026-12-21 — 4); опциональный параметр `maxPendingCommands` |
| Участник базы `ClientBridge.<ИмяБазы>` | токен = идентификатор базы; параметры `baseId`, `baseTitle`. ЗУП ХХ: `ClientBridge.hhhrm_31_karasev`, `bbb6365c-4d65-4e98-813f-7d1bac06122d`; ControlCenter: `ClientBridge.v83_ControlCenter_EKarasev`, `d0f296d8-9c9e-44d3-9c69-74efed9af823` |
| Типы пакетов `ClientBridge.reverseCommand` / `reverseResult` | с v0.5 не используются; элементы справочника остались, пакетов нет |

Общие параметры всех 7 правил: `RelativeURL`, `HTTPMethod=POST`, **`PackagesFormat=REST`**, `commandTtlMinutes=10`, `resultTtlMinutes=10`, `aerostatTtlSec=180`, `proc*` (однострочные вызовы модуля). Транспорт `api → ws_rest`.

Сценарий каждого правила: `ПоместитьЗапросВХранилище~1~LoadOnly="True"` → executeCode процедур → `ВыполнитьМетодКоннектора~1~Method="InterruptSession"; InterruptSession="True"` (сессия не сохраняется, пакетов нет).

| Правило | Источник → Приёмник | Процедуры |
|---------|---------------------|-----------|
| `/ping` | Bases → Эта база | `aerostat`, `pingResponse` |
| `/command` | Bases → Эта база | `commandResponse` |
| `/result` | Bases → Operator | `resultResponse` |
| `/send` | Operator → Bases | `sendResponse` (база должна быть в группе-приёмнике; лимит очереди) |
| `/results` | Operator → Эта база | `resultsResponse` |
| `/confirmResults` | Operator → Эта база | `confirmResultsResponse` |
| `/online` | Operator → Эта база | `online` |

`baseId` для правил базы берётся из параметра участника-источника (подменить чужой через тело нельзя).

---

## 4. Протокол (для агента-инициатора)

`POST http://office.profaliance.ru/devops/hs/reverseremote/<метод>`, JSON UTF-8, заголовок **`token`** (строчными). HTTP всегда 200 — смотреть JSON `code`; полезная нагрузка в `response`. При успехе `reason` = `InterruptSession: Session interrupted` (это норма).

| Метод | Тело | Ответ |
|-------|------|-------|
| `send` | `{baseId, title, ttlMinutes?, expectedMinutes?, command:[{Класс, Контекст: "Сервер"/"Клиент", Код, ИдШага?}]}` | `{commandId, expiresAt, receiver}` |
| `results` | `{}` | `[{resultId, commandId, baseId, instanceId, receivedAt (UTC, Z), result}]` — все базы, фильтровать по `commandId` |
| `confirmResults` | `{Packages:[{id: resultId}]}` | `{confirmed}` — сколько реально погашено |
| `online` | `{baseId?}` | `[{baseId, instanceId, user, computer, version, active, firstSeen, lastSeen, pingCount, participant}]` |

**Очередь занята:** `send` → `code = 500`, `reason` содержит `Command queue is full: N of N commands are waiting for base '…'`. Повторять через **60 с**, не более 10 раз (`rr_call.py` / `rr_test_first10.py` делают это сами). Ответ живёт 10 минут — забирать раньше.

Код шага выполняется в модуле формы CB; данные отдавать через `Переменные.Вставить(...)` — массивы структур/примитивы (ТаблицаЗначений на клиент не передаётся; ссылки → строки при упаковке). `result` = `{Успех, Шаги[{Класс, ИдШага, Контекст, Успех, Ошибка, СтрокКода, ДлительностьМс}], Переменные, ИдЗадачи, ДлительностьМс}`.

Методы базы (вызывает CB): `ping`, `command`, `result` (тело `{baseId, instanceId, user, computer, version, active, commandId, Packages:[{id: commandId}], result}`).

---

## 5. Обработка ClientBridge 1.1.2.261221

- Флаг «Reverse remote (DevOps)», при открытии = Истина; строка состояния `Connected | команд: N | пинг 60 с | ЧЧ:мм:сс`.
- БазаId: константа БСП `ИдентификаторИнформационнойБазы`, иначе `ХранилищеОбщихНастроек` (пользователь `ClientBridge`). ИнстансId — новый UUID на каждое открытие.
- Пинг одноразовым обработчиком ожидания: 60 с, после выполненной команды — 5 с в течение 10 мин. При `pending > 0` — цикл `/command → выполнить → /result` до пустой очереди (максимум 50). Во время выполнения не пингует (синхронно).
- `API rules not found` → `Disconnected`, пинги продолжаются.
- Исключение при выполнении команды → ответ с `Успех=Ложь, Ошибка` (команда не зацикливается).
- Журнал формы — не более 10 000 строк (`МаксимумСтрокЖурнала`): строка добавляется снизу, лишние срезаются сверху. Журнал — реквизит формы и уходит на сервер с каждым контекстным вызовом (`ВыполнитьШагНаСервере`): 10 000 строк ≈ 0,5–1 МБ на шаг.
- Локальный режим (ФЗ `ClientBridge`) — только если в базе есть модуль `ООП`. Зависимости от `КоннекторJSON` нет.
- Протокол с DevOps в v0.5 не менялся: 1.1.1 работает с расширением 1.1.2.

---

## 6. Грабли (проверено)

- **Формат XML 2.21** (выгрузка Коннектора) не читается платформой 8.3.27 → ставить `version="2.20"`.
- **Заимствованный язык с uuid Коннектора** → «Конфликт внутренних идентификаторов у объекта Язык.Русский», расширение ставится, но в сеансе **отключено**. Лечение: свой uuid + `KeepMapping…=false`.
- **HTTP-сервис расширения → 403** «Недостаточно прав для использования ресурса с данным HTTP методом» без роли с `Use` на метод.
- После `Записать()` расширения его метаданные в текущем сеансе не видны — роли назначать отдельным вызовом.
- **`PackagesFormat=REST`** обязателен в параметрах api-правила, иначе «Parameter 'PackagesFormat' is not specified in rules».
- **Заголовок `token` регистрозависим**: Python `urllib` шлёт `Token` → «There is no 'token' parameter in headers». Использовать `http.client` / curl.
- Шаг сценария без «Прерывать по ошибке» сбрасывает `code` в 200 — ключевые шаги с флагом. Но исключение в шаге с флагом Коннектор обрабатывает **с сохранением сессии** — поэтому процедуры модуля перехватывают исключения сами.
- **`InterruptSession`**: `ПрерватьСессию = "БезСохранения"` → `Коннектор.ВыполнитьМетод` выходит сразу после шага, без записи `КоннекторСессии` и перезаписи пакетов; ответ api собирает `КоннекторAPI` после возврата, поэтому он цел. `executeCode` параметр `InterruptSession` **игнорирует** — нужен отдельный шаг `Method="InterruptSession"`. В «Найти пакеты» `InterruptSession="True"` при пустой выборке прерывает сессию до шага с ответом (нет параметра — прерывание с сохранением; `False` — идти дальше).
- **`ФоновоеЗадание.Отменить()` асинхронен (≈ 3 с для держателя с `pauseAsBackgroundJob(1)`)**: задание ещё «Активно». В первой сборке v0.5 CB получил ту же команду повторно сразу после `/result` и выполнил дважды. Решение — исключать команды с активным заданием ответа (оно видно сразу) и ждать `ОжидатьЗавершенияВыполнения(5)` в `/confirmResults`.
- Сообщение фонового задания появляется не сразу после `ФоновыеЗадания.Выполнить` (до ~1 с). 20 МБ в `СообщениеПользователю.Текст` проходят без потерь.
- `ЗаполнитьЗначенияСвойств(Приёмник, Источник, "Список")` падает, если в источнике нет поля из списка (так упала CB 1.1.0 на `ИдШага`).
- Числа в параметрах пакета (строка 1000) пишутся с разделителем групп (`1 000`) — числа форматировать `ЧГ=`.
- executeCode через connectorapi: многострочный литерал обязан иметь `|` в начале строк; `Если (Новый Файл(…)).Существует() Тогда` не компилируется; псевдоним `Правила` для `Справочник.КоннекторПравила` в соединении с `КоннекторСессии` — «Неоднозначное поле»; `Подтвержден` у пакета — дата, не булево. Таймаут `connectorapi_1c.py` по умолчанию 120 с (сервер продолжает работу) — для долгих скриптов `--timeout 900`.
- Файл пакета Коннектора: `<SessionStorage>\Ok\<гггг>\<ММ>\<дд>\<ИмяФайла>` по `Получен` (ошибочные — `Bad`).
- Скрипты для `hhhrm_vm` через connectorapi не возвращают `СтруктураОтвета` — писать результат в файл `/media/psf/Documents/Cursor/...`.
- Учётка тонкого клиента ЗУП ХХ на VM — `Usr`/`Pwd` в атрибуте `ib` файла `v8_SelfStorage_Acc/default.hhhrm_31_karasev.vrd` (не `~/default.hhhrm_31_karasev.vrd` на VM). `pkill -f` в `ssh` убивает сам ssh-шелл (шаблон в его командной строке) — использовать скрипт.
- Скриншот VM недоступен (Wayland запрещает); для Computer Use нужна запись экрана на маке.

---

## 7. Чек-лист: подключить новую базу

1. Открыть CB в базе → в журнале строка `База <id>, экземпляр <uuid>`; статус `Disconnected`.
2. В `setup_entities.bsl` подставить `%OPERATOR_TOKEN%`, `%BASE_ID%`, `%BASE_NAME%`, `%BASE_TITLE%` (во временной копии, токен не коммитить) или добавить участника вручную: токен = id, параметры `baseId`, `baseTitle`, включить в `ClientBridge.Bases`.
3. Через ≤ 60 с статус `Connected`, база видна в `/online`.

Обновить расширение: правка XML → `ssh ubuntu 'bash …/devops_extension/build_cfe.sh'` → проверка `1cv8 DESIGNER /F /tmp/rr_build_ib /CheckModules -Server -ThinClient -Extension ReverseRemote` → подставить base64 в `install_extension.bsl` → `connectorapi_1c.py --profile devops code-file` → `check_extension.bsl`. Если менялись имена процедур — сразу `setup_entities.bsl` (между установкой и правилами старые правила ссылаются на несуществующие процедуры). Без Basic-авторизации: `env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER`.

## Версия 1.1.3.261228

- Все серверные методы формы ClientBridge используют `&НаСервереБезКонтекста`.
- На DevOps пинги сохраняются в стандартном хранилище общих настроек: объект `ClientBridgePing`, ключ `БазаId:ИнстансId`, пользователь `ClientBridge`. Для пингов фоновые задания больше не создаются; старые задания `ClientBridgePing` отменяются при миграции. Просроченные записи удаляются при `/online`. Команды и ответы по-прежнему передаются через фоновые задания.
- Копия выпуска: Яндекс Диск, `Загрузки/ClientBridge_1.1.3.261228.epf`.
