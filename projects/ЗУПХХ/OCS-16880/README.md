# OCS-16880 — описание таблицы Trino.hive.billing_1c.manager_sale_bonus

Jira: https://jira.hh.ru/browse/OCS-16880  
Клон: https://jira.hh.ru/browse/AN-26580  
Связано: https://jira.hh.ru/browse/OCS-15448  
Параллельно: [OCS-17075](../OCS-17075/) (та же витрина / вьюха `ManagerSales_Bonus_2019`)

## Суть

Для переноса отчётов на golden layer аналитикам нужно **дополнить описание полей** таблицы `Trino.hive.billing_1c.manager_sale_bonus` в analytics-docs.

Шаблон docs: https://forgejo.pyn.ru/hhru/analytics-docs/src/branch/master/billing_1c/manager_sale_bonus.md

## Что требуют коллеги (таблица полей)

Вложение из Jira: [manager_sale_bonus.md](manager_sale_bonus.md)

Пустые / требуют заполнения:

| Блок | Статус в шаблоне |
|---|---|
| Значимые поля (тип + описание) | почти все описания пустые; заполнены только `sum`, `bill`, `seller_id` |
| Ключ таблицы | `[ТРЕБУЕТСЯ ЗАПОЛНЕНИЕ]` |
| Методика сбора (бизнесово) | `[ТРЕБУЕТСЯ ЗАПОЛНЕНИЕ]` (выше есть черновик от аналитиков) |
| Скрипт сбора | `[ТРЕБУЕТСЯ ЗАПОЛНЕНИЕ]` + ссылка на airflow SQL |
| Частота обновления | `[ТРЕБУЕТСЯ ЗАПОЛНЕНИЕ]` (есть черновик «случайное время») |

## Текст вьюхи (прод SQL)

Приложил Субботин П. (комментарий 24.08.2026): [ManagerSale_Bonus_2019.sql](ManagerSale_Bonus_2019.sql)

База (комментарий Карасева): `1c-prod-sql-04`

Важно: в OCS-17075 уже разбирали SP/синк `ManagerSales_Bonus_2019` на `mssql19.dwh_import` — это **буферный слой** той же сущности. Здесь задача не менять структуру, а **описать поля** для docs / Trino.

## Источники полей (реверс)

- [field_sources.md](field_sources.md) — объект: docs → SQL → метаданные 1С
- [storage_dump.txt](storage_dump.txt) — вывод `ПолучитьСтруктуруХраненияБазыДанных`
- [bsl_storage_fields_manager_sale_bonus.bsl](bsl_storage_fields_manager_sale_bonus.bsl) — скрипт дампа

## Окружение / контакты из описания

- Owner карточки Arenadata: n.gavrev (Гаврев Никита)
- Проблемы данных 1С → OCSSUP; загрузки → DWH
- `seller_id`: 1 = Хэдхантер, 9 = ЦОЗ
- Фильтр соискательских: `trim(object_code) IS NULL OR trim(object_code) <> '80'`
