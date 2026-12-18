# OCS-17064 — DEVELOPER-SUMMARY (этап B)

**Дата:** 14.09.2026 (Europe/Moscow)  
**Роль:** разработчик  
**Jira:** https://jira.hh.ru/browse/OCS-17064  
**Форвард code review:** `20260915_000421_OCS-17064_DEVELOPER-FORWARD-CODEREVIEW-employee-contract-expression.md`  
**Устаревший форвард CR:** `20260914_234926_…CODEREVIEW…` (включал B8b)

## Что сделано

1. В `ххИнтеграцияEDP` Expression-helpers (EXTCODE OCS-17064):
   - `_СотрУвольнениеДокумент` / `_СотрУвольнениеДокументОбъект`
   - `_СотрУвольнениеРежимЗначение` / `_СотрУвольнениеРежимПереход`
   - `_СотрУвольнениеTerminationType` → `TERMINATION` / `TRANSFER` / `Неопределено`
   - `_СотрУвольнениеОрганизацияПереходаEdpId` → UUID / `Неопределено`
2. **B8b снят владельцем / тимлидом:** подписка `ххУвольнениеОбработкаПроверкиЗаполнения` и handler удалены (ADR-1 отменён). Заполненность — только UI/ПВХ (B8a/B8c).
3. Макеты JSON/Model не трогались.

## Изменённые / созданные файлы

| Файл | Действие |
|------|----------|
| `hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` | helpers |
| `hrm_dev/CommonModules/ххОбработчикиПодписокНаСобытия/Ext/Module.bsl` | handler B8b удалён (EXTCODE было/стало) |
| `hrm_dev/EventSubscriptions/ххУвольнениеОбработкаПроверкиЗаполнения.xml` | удалён |
| `hrm_dev/Configuration.xml` | подписка убрана из дерева |
| `hrm_dev/ConfigDumpInfo.xml` | запись подписки убрана |
| `OCS-17064/connectorapi_selfcheck_employee_termination_expression.bsl` | без B8b |
| `OCS-17064/listfile_partial_load_ocs17064.txt` | откат: module + Configuration.xml |

## Самопроверка connectorapi

| | |
|--|--|
| Профиль | `hhhrm_vm` |
| Загрузка отката | `vm_partial_load_config.sh --profile dev`, DESIGNER exit=0, UpdateDBCfg ok |
| Selfcheck | `code: 200`, без кейсов B8b |
| Probe подписки | `subscription_exists: false` |
| Дата | 14.09.2026 ~24:04 MSK |

Метрики: B2 TERMINATION (synthetic), B3 TRANSFER, B5 UUID, B4/B6 null, B1 date.

## Чеклист

- [x] B8b удалён из конфигурации и VM
- [x] Expression без изменений по смыслу
- [x] Selfcheck 200 без B8b
- [x] Форвард code review обновлён
