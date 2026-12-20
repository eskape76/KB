---
title: 'Client Bridge — Reverse Remote: как реализовано (v1, декабрь 2026)'
tags:
- clientbridge
- connector
- devops
- reverse-remote
- runbook
- docs
visibility: private
---

# Client Bridge — Reverse Remote: как реализовано (v1, декабрь 2026)

Обратный канал: обработка ClientBridge в любой базе пингует DevOps-Коннектор, забирает команды и возвращает ответы. Инициатор команд — агент Cursor (участник `ClientBridge.Operator`). ТЗ: `projects/clientbridge/docs/tz-reverse-remote.md` (v0.3 + раздел отклонений v0.4). Этот документ — что реально работает.

Проверено 2026-12-20: ЗУП ХХ (`hhhrm_31_karasev`, Ubuntu VM) получила через DevOps команду «первые 10 физлиц» и вернула ответ; цикл send → result ≈ 2 с после пинга.

---

## 1. Где что лежит

| Что | Где |
|-----|-----|
| Расширение DevOps (XML) | `~/Documents/Cursor/clientbridge/devops_extension/ReverseRemote/` |
| Сборка `.cfe` на VM | `clientbridge/devops_extension/build_cfe.sh` → `ReverseRemote.cfe` |
| Скрипты DevOps (connectorapi executeCode) | `clientbridge/devops_setup/`: `install_extension.bsl` (плейсхолдер `%CFE_BASE64%`), `check_extension.bsl`, `grant_role.bsl`, `setup_entities.bsl` (плейсхолдеры токенов), `recon_*.bsl`, `zup_base_id.bsl` |
| Тест «первые 10 физлиц» | `clientbridge/devops_setup/rr_test_first10.py [ждать_сек] [версия_CB]` |
| Обработка | `clientbridge/ClientBridge/…` → `ClientBridge.epf` (`build_epf.sh`), версия в `VERSION` / `CHANGELOG.md` |
| Модуль аэростата (текст) | `clientbridge/oop_modules/ClientBridgePing.bsl` (синхронизировать с `КодМодуляАэростата()` в модуле расширения) |
| Запуск CB в ЗУП ХХ на VM | `clientbridge/launch_zup_vm.sh` (учётка из vrd) |
| Токен Operator | `~/.config/clientbridge/operator_token` (600), вне git |

---

## 2. Расширение `ReverseRemote` на DevOps

Установлено в `http://office.profaliance.ru/devops`, версия **1.0.3.261220**, безопасный режим выкл.

| Объект | Суть |
|--------|------|
| HTTP-сервис `ReverseRemote` | корень `reverseremote`, шаблон `/*`, POST → `apiPOST`: `Вычислить("КоннекторAPI")` → `СформироватьОтветМетода(ВыполнитьМетод(Запрос, "POST"))`. Маршрутизация — правилами по `RelativeURL` |
| Общий модуль `ReverseRemote` (сервер) | `aerostat`, `pingResponse`, `commandResponse`, `resultResponse`, `setReceiver`, `sendResponse`, `resultsResponse`, `online`; все с сигнатурой `(СтруктураСессии, СтрокаСценария)`; вызываются из правил через executeCode |
| Роль `ReverseRemoteПользовательВебСервиса` | только `Use` на `HTTPService.ReverseRemote.URLTemplate.API.Method.POST`. Назначена тем, у кого есть роль Коннектора `ПользовательВебСервиса`: `e.karasev`, `jobDataTransfer`, `testClient` |
| Язык `Русский` (заимствован) | **свой** uuid, `KeepMappingToExtendedConfigurationObjectsByIDs=false` |

Коннектор не изменялся. Из executeCode Коннектора модуль `ReverseRemote` виден напрямую (`ReverseRemote.aerostat(...)`); из модуля расширения Коннектор вызывается поздним связыванием `Вычислить("Коннектор")`.

### Аэростат (last seen)

Фоновое задание `ООП.ФоновоеЗадание` с наименованием `ClientBridgePing:<baseId>:<instanceId>`: пишет сообщение `ClientBridge:PING:<JSON состояния>` и живёт `aerostatTtlSec` (180 с; для долгой команды + `expectedMinutes*60`). Каждый пинг: прочитать состояние старого задания → слить с телом пинга (скаляры) → запустить новое → отменить старые. `/online` читает сообщения активных заданий без удаления.

---

## 3. Сущности DevOps (создаёт `setup_entities.bsl`, идемпотентно)

| Сущность | Значение |
|----------|----------|
| Типы пакетов | `ClientBridge.reverseCommand` (000000015), `ClientBridge.reverseResult` (000000016), маска = имя |
| Участник `ClientBridge.Operator` | токен из `~/.config/clientbridge/operator_token`; параметр `sessionStorage = \\icpm-fs01.profaliance.ru\Connector\v8_DevOps\sessionStorage` |
| Группа `ClientBridge.Bases` | участники-базы |
| Участник базы `ClientBridge.<ИмяБазы>` | токен = идентификатор базы; параметры `baseId`, `baseTitle`. ЗУП ХХ: `ClientBridge.hhhrm_31_karasev`, `bbb6365c-4d65-4e98-813f-7d1bac06122d` |

Общие параметры всех 7 правил: `RelativeURL`, `HTTPMethod=POST`, **`PackagesFormat=REST`**, `typeCommand`, `typeResult`, `commandMaxAgeSec=86400`, `commandTtlMinutes=10`, `aerostatTtlSec=180`, `proc*` (однострочные вызовы модуля). Транспорт `api → ws_rest`.

| Правило | Источник → Приёмник | Сценарий |
|---------|---------------------|----------|
| `/ping` | Bases → Эта база | LoadOnly [прерв] → `aerostat` [прерв] → Найти пакеты (команды мне, не подтверждены, MaxAge, AddParameters `expiresAt, expectedMinutes`, `InterruptSession=False`) → `pingResponse` |
| `/command` | Bases → Эта база | LoadOnly → Найти пакеты (то же + `Count=20; LoadFiles=True`) → `commandResponse` |
| `/result` | Bases → **Operator** | LoadOnly → `confirmPackages` (тело `Packages[].id`, приёмник = источник сессии) → `putPackage` (`typeResult`, InclAttributes `commandId, baseId, instanceId`) → `resultResponse` |
| `/send` | Operator → Bases | LoadOnly → `setReceiver` (участник группы с токеном `baseId`; пишет `expiresAt`, `ttlMinutes` в тело) → `putPackage` (`typeCommand`, InclAttributes `baseId, ttlMinutes, expiresAt, expectedMinutes, title`) → `sendResponse` |
| `/results` | Operator → Эта база | LoadOnly → Найти пакеты (ответы мне, не подтверждены, LoadFiles, AddParameters `commandId, baseId, instanceId`) → `resultsResponse` |
| `/confirmResults` | Operator → Эта база | LoadOnly → `confirmPackages` → ответ `{confirmed}` |
| `/online` | Operator → Эта база | LoadOnly → `online` |

Адресация: команда — Источник Operator, Приёмник база; ответ — Источник база, Приёмник Operator. Поиск «мне» = `SenderReceiver="Receiver"; SwapParties="True"`.

---

## 4. Протокол (для агента-инициатора)

`POST http://office.profaliance.ru/devops/hs/reverseremote/<метод>`, JSON UTF-8, заголовок **`token`** (строчными). HTTP всегда 200 — смотреть JSON `code`; полезная нагрузка в `response`.

| Метод | Тело | Ответ |
|-------|------|-------|
| `send` | `{baseId, title, ttlMinutes?, expectedMinutes?, command:[{Класс, Контекст: "Сервер"/"Клиент", Код, ИдШага?}]}` | `{commandId, expiresAt, receiver}` |
| `results` | `{}` | `[{resultId, commandId, baseId, instanceId, receivedAt, result}]` |
| `confirmResults` | `{Packages:[{id: resultId}]}` | `{confirmed}` |
| `online` | `{baseId?}` | `[{baseId, instanceId, user, computer, version, active, firstSeen, lastSeen, pingCount, participant}]` |

Код шага выполняется в модуле формы CB; данные отдавать через `Переменные.Вставить(...)` — массивы структур/примитивы (ТаблицаЗначений на клиент не передаётся; ссылки → строки при упаковке). `result` = `{Успех, Шаги[{Класс, ИдШага, Контекст, Успех, Ошибка, СтрокКода, ДлительностьМс}], Переменные, ИдЗадачи, ДлительностьМс}`.

Методы базы (вызывает CB): `ping`, `command`, `result` (тело `{baseId, instanceId, user, computer, version, active, commandId, Packages:[{id}], result}`).

---

## 5. Обработка ClientBridge 1.1.1.261220

- Флаг «Reverse remote (DevOps)», при открытии = Истина; строка состояния `Connected | команд: N | пинг 60 с | ЧЧ:мм:сс`.
- БазаId: константа БСП `ИдентификаторИнформационнойБазы`, иначе `ХранилищеОбщихНастроек` (пользователь `ClientBridge`). ИнстансId — новый UUID на каждое открытие.
- Пинг одноразовым обработчиком ожидания: 60 с, после выполненной команды — 5 с в течение 10 мин. При `pending > 0` — цикл `/command → выполнить → /result` до пустой очереди (максимум 50). Во время выполнения не пингует (синхронно).
- `API rules not found` → `Disconnected`, пинги продолжаются.
- Исключение при выполнении команды → ответ с `Успех=Ложь, Ошибка` (команда не зацикливается).
- Локальный режим (ФЗ `ClientBridge`) — только если в базе есть модуль `ООП`. Зависимости от `КоннекторJSON` нет.

---

## 6. Грабли (проверено)

- **Формат XML 2.21** (выгрузка Коннектора) не читается платформой 8.3.27 → ставить `version="2.20"`.
- **Заимствованный язык с uuid Коннектора** → «Конфликт внутренних идентификаторов у объекта Язык.Русский», расширение ставится, но в сеансе **отключено**. Лечение: свой uuid + `KeepMapping…=false`.
- **HTTP-сервис расширения → 403** «Недостаточно прав для использования ресурса с данным HTTP методом» без роли с `Use` на метод.
- После `Записать()` расширения его метаданные в текущем сеансе не видны — роли назначать отдельным вызовом.
- **`PackagesFormat=REST`** обязателен в параметрах api-правила, иначе «Parameter 'PackagesFormat' is not specified in rules».
- **Заголовок `token` регистрозависим**: Python `urllib` шлёт `Token` → «There is no 'token' parameter in headers». Использовать `http.client` / curl.
- Шаг сценария без «Прерывать по ошибке» сбрасывает `code` в 200 — ключевые шаги с флагом.
- `ЗаполнитьЗначенияСвойств(Приёмник, Источник, "Список")` падает, если в источнике нет поля из списка (так упала 1.1.0 на `ИдШага`).
- Числа в параметрах пакета (строка 1000) пишутся с разделителем групп (`1 000`) — числа форматировать `ЧГ=` до `putPackage`.
- `receivedAt` в `/results` — локальное время DevOps без зоны (остальные даты — UTC с `Z`). TODO.
- Скрипты для `hhhrm_vm` через connectorapi не возвращают `СтруктураОтвета` — писать результат в файл `/media/psf/Documents/Cursor/...`.
- Учётка тонкого клиента ЗУП ХХ на VM — `Usr`/`Pwd` в атрибуте `ib` файла `v8_SelfStorage_Acc/default.hhhrm_31_karasev.vrd` (не `~/default.hhhrm_31_karasev.vrd` на VM). `pkill -f` в `ssh` убивает сам ssh-шелл (шаблон в его командной строке) — использовать скрипт.
- Скриншот VM недоступен (Wayland запрещает); для Computer Use нужна запись экрана на маке.

---

## 7. Чек-лист: подключить новую базу

1. Открыть CB в базе → в журнале строка `База <id>, экземпляр <uuid>`; статус `Disconnected`.
2. В `setup_entities.bsl` подставить `%BASE_ID%`, `%BASE_NAME%`, `%BASE_TITLE%` (или добавить участника вручную: токен = id, параметры `baseId`, `baseTitle`, включить в `ClientBridge.Bases`).
3. Через ≤ 60 с статус `Connected`, база видна в `/online`.

Обновить расширение: правка XML → `ssh ubuntu 'bash …/devops_extension/build_cfe.sh'` → подставить base64 в `install_extension.bsl` → `connectorapi_1c.py --profile devops code-file` → `check_extension.bsl` (активно в сеансе, сервис в `Метаданные.HTTPСервисы`). Без Basic-авторизации: `env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER`.
