# OCS-17064 — сверка контракта employee

**Дата:** 14.09.2026  
**Forgejo:** pre-prod `edp.incoming_employee.json` (вставка владельца)  
**Макет 1С:** `hrm_dev` `ххJSON` / `ххModel` обновлены тимлидом по поручению владельца.

## Порядок полей после hired_date

1. `termination_date`
2. `termination_reason`
3. `termination_type` — есть в Forgejo; добавлен в макет 1С
4. далее `hr_bp_person_1c_id` …

`transfer_organization_edp_id` **убран из контракта 16.09.2026 по решению владельца** (в Forgejo поля нет): удалён из `ххJSON_edp_incoming_employee` и из `ххModel_edp_incoming_employee`. Функция `_СотрУвольнениеОрганизацияПереходаEdpId` в `ххИнтеграцияEDP` оставлена (не используется макетом).

## Маппинг (зафиксировано владельцем 14.09.2026)

| JSON | 1С / правило |
|------|-------------|
| `termination_type` | `Увольнение_Режим` → `TERMINATION` / `TRANSFER`; нет док./пустой режим → `null` (как `_eNum_*` → `Неопределено`) |
| ~~`transfer_organization_edp_id`~~ | было: ЗСО `Увольнение_ОрганизацияПерехода`.ПолноеНаименование → UUID **или** `null`; поле из контракта убрано 16.09.2026 |

Обычное увольнение: всегда `TERMINATION`. UI-обязательность: контроль заполненности доп. реквизитов Увольнения.

Черновик Expression: `draft_bsl_sotr_uvolnenie_dop_rekvizity.bsl`.  
Форвард архитектору: `20260914_232304_OCS-17064_TEAMLEAD-FORWARD-ARCHITECT-employee-contract-tz.md`.
