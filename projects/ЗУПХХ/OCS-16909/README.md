# OCS-16909 — registration management_unit for staff_units

[Jira OCS-16909](https://jira.hh.ru/browse/OCS-16909)

## Проблема

При создании новой ШЕ (`Справочник.ШтатноеРасписание`) пакет `edp_incoming_structure` уходит с пустыми `staff_units.management_unit_1c_id` / `staff_units.management_unit_edp_id`.

Источник полей: `Объект.ПодразделениеУпр` в `_ИзвлечьШтатноеРасписание` ← `РегистрСведений.МестоПозицииШтатногоРасписанияВСтруктуреПредприятия`. На момент первой записи ШЕ в регистре ещё нет строки.

## Фикс (проверен локально)

В параметры участника `edp_incoming_structure` добавить триггер на запись регистра (паттерн как у `ххИсторияСвязиПозицииИУправленческойКатегории`):

1. `objectType` = `РегистрСведенийНаборЗаписей.МестоПозицииШтатногоРасписанияВСтруктуреПредприятия`
2. `preprocess.РегистрСведенийНаборЗаписей.МестоПозицииШтатногоРасписанияВСтруктуреПредприятия`:

```
&preprocess.СправочникОбъект.ШтатноеРасписание
СтруктураСессии["eventSource"] = ?(ЗначениеЗаполнено(СтруктураСессии.eventSource.Отбор.Позиция.Значение)
	, СтруктураСессии.eventSource.Отбор.Позиция.Значение
	, ?(СтруктураСессии.eventSource.Количество() > 0, СтруктураСессии.eventSource[0].Позиция, Неопределено)
);
```

Первый пакет при создании ШЕ может уйти без management_unit; после записи регистра уйдёт повторный с заполненными полями.

Предыдущий разбор: чат [management_unit staff_units](ff6a3f33-d050-4565-9fa8-92db7e156483).

## Решение: что кладём в хранилище

Срез сравнения: `connector_settings_storage.json` vs `connector_settings_dev_20260721.json` (2026-07-21).

| # | Объект | Решение |
|---|--------|---------|
| — | `edp_incoming_compensation` | целиком из **прода HH** `hhhrm.31` |
| 1 | `edp_incoming_structure` | из **dev** (триггер `МестоПозиции…` + preprocess) |
| 2 | `edp_incoming_employee` | целиком из **dev**, без `source_offset_1c` |
| 3 | `EDP.Entities.PostponedRegistration` | из **прода** `hhhrm.31` (в т.ч. `Count=100`; `confirmPackages` включён) |
| 4 | `EDP.Kafka.Produce` | из **прода** `hhhrm.31` (в т.ч. `Count=5`) |
| 5 | `EDP.head_individual` | из **прода** `hhhrm.31` |

## Прототип для хранилища

- `connector_settings_storage_prototype.json` — полный прототип (13 объектов)
- `connector_settings_storage_prototype.MANIFEST.json` — откуда взят каждый объект

База: хранилище. Из **dev**: structure, employee (без `source_offset_1c`). Из **прода HH**: compensation, PostponedRegistration, Produce, head_individual.

Cleanup в прототипе: удалены неиспользуемые `procPostProcess` (`EDP.Topics`) и выключенный шаг 5 `EDP.Entities.Registration` (`&procPostProcess`).

## Файлы

| Файл | Назначение |
|------|------------|
| `connector_settings_storage.json` | Эталон настроек из текущего хранилища |
| `connector_settings_dev_20260721.json` | Срез dev |
| `connector_settings_dev_20260720.json` | Предыдущий срез dev |
| `connector_setting_prod_hhhrm.31_20260721.json` | Срез прода hhhrm.31 |
| `edp_incoming_employee_for_storage.json` | Участник employee (dev минус `source_offset_1c`) |
| `connector_settings_storage_prototype.json` | Прототип объединения |
| `connector_settings_storage_prototype.MANIFEST.json` | Манифест решений |
