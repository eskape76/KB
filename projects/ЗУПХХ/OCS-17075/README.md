# OCS-17075 — атрибуты счёта и валюты в ManagerSales_Bonus_2019

Jira: https://jira.hh.ru/browse/OCS-17075  
Смежная: https://jira.hh.ru/browse/DGL-57

## Запрос заявителя

Добавить во вью / таблицу `mssql19.dwh_import.dbo.ManagerSales_Bonus_2019`:

| Предлагаемое имя | Смысл | Пример |
|---|---|---|
| `currency_code` | Символьный код валюты | — |
| `invoice_number` | Краткий номер счёта на оплату | `1806177/Ф/22-Р-1-1` |
| `invoice_desc` | Полное название счёта | `Счет покупателю 1806177/Ф/22-Р-1-1 от 31.10.2024 0:00:00` |

## Артефакты

- `ManagerSales_Bonus_2019_Sync.sql` — SP `[dbo].[ManagerSales_Bonus_2019_Sync]` (бонусы, скрипт 23.09.2026).
- `ManagerSales_Bonus_2019_SyncReferences.sql` — SP `[dbo].[ManagerSales_Bonus_2019_SyncReferences]` (зеркало `_Reference33` + full `_Reference84` / `_Reference12221`).

### Что уже тянется в локальный `_Reference33`

DDL: `ddl_Reference33.sql`

`_IDRRef, _Code, _Description, _Fld9430, _Fld11691RRef, _Fld11701, _Fld12478, _Fld12479`

Валюты в списке **нет**.

### Песочница (linked из SSMS не пускает)

Валюту **не** зеркалим отдельно: remote join `_Reference33` × `_Reference20`, в пробу пишем `currency_number` / `currency_code` (`руб.` → `RUB`).

| Файл | Назначение |
|---|---|
| [ddl_Reference33_OCS-17075.sql](ddl_Reference33_OCS-17075.sql) | базовая таблица пробы |
| [ddl_Reference33_and_20_currency_probe.sql](ddl_Reference33_and_20_currency_probe.sql) | колонки `currency_*`, drop лишнего `_Reference20_OCS-17075` |
| [sql_jobstep_probe_currency.sql](sql_jobstep_probe_currency.sql) | текст шага job |
| [sql_create_job_probe_Reference33.sql](sql_create_job_probe_Reference33.sql) | пересоздать job `ocs17075_probe_Reference33` |
| [storage_currency_fields.md](storage_currency_fields.md) | маппинг `_Fld739RRef` / `_Reference20` |

Порядок: DDL базы → DDL currency → recreate job → `sp_start_job` → SELECT.

## Как устроен синк сейчас (кратко)

1. Удалённый checksum по `_AccumRg12227` (регистр «бонусы менеджеров») → сравнение с локальной `Manager_SalesBonus_2019_Checksum`.
2. По изменённым дням порциями (`@maxcountconditions`, default 50) тянется remote-выборка в `ManagerSales_Bonus_2019_temp` (через `OPENQUERY`).
3. Локально: delete/insert в `ManagerSales_Bonus_2019` + обновление checksum.

Важно: первый вариант `@remotequery_getdata` (с join на договор / Bill / FullBill на remote) **перезаписывается** вторым. Рабочий remote-запрос тянет только измерения регистра + `DogovorIDRRef`. Реквизиты договора (`Bill`, `FullBill`, `EmployerID`, `PaymentType`) и `ObjectCode` дособираются **локально** в `@localquery_updatechecksum` join'ами на `_Reference33` / `_Reference84` / `_Reference12221` (ожидается, что справочники уже на стороне `dwh_import`).

Уже есть в целевой таблице:

- `Bill` ← `Dogovor._Fld9430`
- `FullBill` ← `Dogovor._Description`

По примерам заявителя `invoice_*` похожи на **документ «Счёт на оплату покупателю»**, а не на реквизиты договора. Нужно сверить: не путают ли `Bill`/`FullBill` с нужными полями, и откуда брать валюту (договор / счёт / регистр).

## Окружение из комментариев Jira

- Прод SQL (упоминание): `1c-prod-sql-04`
- Копия РСБУ для разработки: `Srvr="1c-dev-app-03";Ref="hhbuh_30_NewSeller_karasev";` (развернул Нагель, 04.09.2026)

## Открытые вопросы

1. `invoice_number` / `invoice_desc` — это новые колонки или переименование/дубль существующих `Bill` / `FullBill`?
2. Откуда в метаданных БУХ 3.0 брать счёт на оплату и валюту относительно строки `_AccumRg12227` (через договор? регистратор? отдельное измерение/ресурс)?
3. Меняем только локальную таблицу + SP, или ещё view поверх `ManagerSales_Bonus_2019`?
4. Нужен ли полный ресинк истории после добавления колонок (checksum по дням сам перетянет только изменившиеся дни; новые колонки на «неизменённых» днях останутся NULL без принудительного refresh)?
