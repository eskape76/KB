# connectorapi — прод КЦ Дебет51 (`v82_ControlCenter`)

Снимок проверен **2026-12-03**, режим **только чтение** (без изменений в ИБ и без публикации в хранилище).  
VPN **dt51** обязателен.

## Строка ИБ → URL публикации

| Поле | Значение |
|------|----------|
| Строка ИБ | `Srvr="v82_ControlCenter.1C.dt51.lan";Ref="v82_ControlCenter";` |
| Имя публикации | `v82_ControlCenter` (= имя базы / `Ref`) |
| Корень публикации | `http://v82_ControlCenter.1C.dt51.lan/v82_ControlCenter/` |
| execquery | `http://v82_ControlCenter.1C.dt51.lan/v82_ControlCenter/hs/connectorapi/execquery` |
| DNS / IP | CNAME → `dt51-1c01.dt51.lan` → `192.168.3.33` (корень публикации HTTP 200) |

Веб-сервер — **IIS** (не Apache VM). Без HTTP Basic на `/hs/…` → **401**.

## Доступ

| Параметр | Значение |
|----------|----------|
| HTTP Basic (IIS) | пользователь `Карасев Евгений Сергеевич`, пароль `express76` |
| Токен API (query `?token=`) | `27d7d945-e98b-4ed2-a2bf-c2b9dac1d5b0` |
| Участник токена | `external` (ТЧ `КоннекторУчастники.Токены`, активен) |
| Правило API | `external remote exchange` (код `000000004`) |

Токен `cursor` (как на VM Ubuntu) на проде **не** заведён → `API rules not found for token 'cursor'…`.

### Пример вызова (чтение)

```bash
export CONNECTOR_BASE='http://v82_ControlCenter.1C.dt51.lan/v82_ControlCenter/hs/connectorapi/execquery'
export CONNECTOR_TOKEN='27d7d945-e98b-4ed2-a2bf-c2b9dac1d5b0'
export CONNECTOR_HTTP_USER='Карасев Евгений Сергеевич'
export CONNECTOR_HTTP_PASSWORD='express76'
# unset OFFICE_EKARASEV_PASSWORD   # иначе клиент может подтянуть чужой Basic
python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py code-file ./probe.bsl
```

Тело: JSON с `executeCode` и/или `query`. Ответ: `{ "code", "reason", "response" }`.

## ИБ (факт с execquery)

| Параметр | Значение |
|----------|----------|
| Строка соединения | `Srvr="v82_ControlCenter.1C.dt51.lan";Ref="v82_ControlCenter";` |
| Пользователь сеанса HTTP | `Карасев Евгений Сергеевич` |
| Платформа | `8.3.27.2074` |
| ОС сервера | Windows Server 2019 (Build 17763) |
| Конфигурация | `КонтрольныйЦентр` / «Контрольный центр» `2.0.0.8` |
| Модуль `Коннектор` | есть |
| HTTP-сервис `КоннекторAPI` | есть, `КорневойURL=connectorapi`, шаблон `/*` (POST/GET/PUT) |
| HTTP-сервис `Коннектор` | `КорневойURL=connector` |

`sessionStorage` у участника «Эта База»: `c:\UpdateCenterFiles\SessionStorage`.

## Правило API `external remote exchange`

| Поле | Значение |
|------|----------|
| Код | `000000004` |
| Активно | да |
| Источник | `external` (`ИсточникТранспорт=api`) |
| Приёмник | `local base` (`ПриемникТранспорт=WS_REST`) |
| `PackagesFormat` | `REST` |
| `HTTPMethod` | `POST` |
| `relativeURL` | `/execquery` |

Сценарий:

1. `executeCode` → `code="&procExecQuery"` (параметр участника `external`)
2. `InterruptSession` → `InterruptSession="True"` (**без сохранения** сессии в РС `КоннекторСессии`)

`reason` в успешном ответе обычно: `InterruptSession: Session interrupted` — это норма для этого правила, не ошибка. Данные — в `response`.

### Параметры участника `external` (процедуры)

| Имя | Назначение |
|-----|------------|
| `procExecQuery` | разбор тела: при `query` → CSV в `response`; затем `&procExecuteCode` |
| `procGetStructure` | `Структура = JSON(тело)`, `S = СтруктураСессии` |
| `procTableToCSV` | выгрузка таблицы запроса в TSV/CSV |
| `procExecuteCode` | `Выполнить(Структура.executeCode)`; при ошибке `code=500` |

В `executeCode` класть результат так: `S.Вставить("СтруктураОтвета", …)`.

## Участники (прод)

| Наименование | Код | Ключевые параметры |
|--------------|-----|--------------------|
| `external` | `000000004` | токен API (см. выше); `procExecQuery` / `procExecuteCode` |
| `local base` | `000000005` | (пусто) |
| `Эта База` | `000000002` | `sessionStorage=c:\UpdateCenterFiles\SessionStorage` |
| `v8_Debet51_Acc` | `000000001` | `host=dt51-1c01`, `relativeURL=/v8_Debet51_Acc/hs/connectorapi/prepareinvoice`, `token=f266d141-4731-48f0-8fca-f3bf5bf02abe`, `SSL=False` |
| `Биллинг.Провайдер.БезусловнаяПодстановка` | `000000003` | `Processing=Обработка.БиллингПровайдерБезусловнаяПодстановка` |

Токены в ТЧ: на снимке активен **только** токен `external` = `27d7d945-…`.

## Прочие правила (не API execquery, для контекста)

| Правило | Источник → приёмник | Транспорт | Initiative UID |
|---------|---------------------|-----------|----------------|
| `InvoicePreparation` | Эта База → v8_Debet51_Acc | initiative → WS_REST | `1e60154b-f1bf-40c2-840d-86ad69b6f6b6` |
| `Billing.Providers.Orchestrator` | Биллинг.Провайдеры → Эта База | initiative | `9d5d76f3-7ec3-4a5d-a504-944b9e4809a0` |
| `Billing.Providers.RunProvider` | БезусловнаяПодстановка → Эта База | initiative | `b529b277-5a57-404f-b339-98f260bc8dc5` |

## Метаданные с префиксом «Коннектор» (фрагмент)

Справочники: `КоннекторПакеты`, `КоннекторУчастники`, `КоннекторПравила`, `КоннекторТипыПакетов`, `КоннекторПараметрыМодулей`, `КоннекторГруппыУчастников`, `КоннекторВидыФайлов`, `КоннекторПользователи`.  
РС: `КоннекторСессии`.  
ОМ: `Коннектор`, `КоннекторAPI`, `КоннекторJSON`, `КоннекторМодульПровайдеры`, …

## Отличие от VM Ubuntu

| | VM (`v8_Debet51_ControlCenter`) | Прод (`v82_ControlCenter`) |
|--|----------------------------------|----------------------------|
| URL | `http://10.211.55.4/v8_Debet51_ControlCenter/hs/connectorapi/execquery` | `http://v82_ControlCenter.1C.dt51.lan/v82_ControlCenter/hs/connectorapi/execquery` |
| Токен | `cursor` | `27d7d945-e98b-4ed2-a2bf-c2b9dac1d5b0` |
| Basic | часто в `default.vrd` / без IIS | IIS Basic = пользователь 1С Карасев |
| VPN | не нужен (Parallels) | **dt51** |

Канон VM: [vm.md](./vm.md). Хранилище конфигурации прод КЦ — там же (tcp `dt51-1c01…/v82_ControlCenter`).

## Регламент для агентов

- Без согласования с владельцем — **только чтение** через connectorapi.
- Не сидить правила/токены, не писать документы/РС, не публиковать в хранилище.
- Не путать токен API КЦ с токеном участника Бух `prepareinvoice`.
