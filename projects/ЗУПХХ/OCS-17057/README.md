# OCS-17057 — EDP. Дата увольнения и данные из staff_unit

## П.1 — `termination_date` + postponed в 19:00

**Согласовано с заказчиком (актуально):**

1. В JSON `employee.termination_date` = дата увольнения из приказа (`ТекущиеКадровыеДанныеСотрудников.ДатаУвольнения` / документ).
2. Отложенное событие по `Документ.Увольнение` создаётся на **дату увольнения в 19:00:00** (последний рабочий день, блокировка учётки вечером). Не на следующий день.

**Было:**

- `termination_date` ← `_СотрПриемУвольнение` → `Период` состояния «Увольнение» (= дата приказа + 1).
- `_connector_package` для Увольнения: `КонецДня(ДатаУвольнения)+1`.

**Стало:**

- expression в `ххModel_edp_incoming_employee`: `_Дата(_СотрКадровыеДанные(Объект, "ДатаУвольнения", Кэш))` (как `hired_date`).
- `_connector_package`: `НачалоДня(Объект.ДатаУвольнения)+19*60*60` (без пробелов/запятых — важно для `СтрЗаменить`/`СтрРазделить` в функции).

Файлы:

- [hrm_dev/.../ххModel_edp_incoming_employee/Ext/Template.xml](../hrm_dev/CommonTemplates/ххModel_edp_incoming_employee/Ext/Template.xml)
- [hrm_dev/.../ххИнтеграцияEDP/Ext/Module.bsl](../hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl)
- [connectorapi_vm_p1_termination_and_postpone.bsl](connectorapi_vm_p1_termination_and_postpone.bsl) — проверка на `hhhrm_vm`

## П.2 (позже) — staff_unit уволенного

После увольнения в EDP пустые должность / руководитель / УС.
