# OCS-17064 — QA-RESULT (этап B, Expression employee без B8b)

**Jira:** https://jira.hh.ru/browse/OCS-17064  
**Дата:** 15.09.2026 00:11 (Europe/Moscow)  
**Роль:** QA  
**Вход:** `20260915_000722_OCS-17064_CODEREVIEW-FORWARD-QA-employee-contract-expression.md`  
**Резолюция:** готово к приёмке

---

## Прогоны VM (`hhhrm_vm`)

| Скрипт | code | Итог |
|--------|------|------|
| `connectorapi_selfcheck_employee_termination_expression.bsl` | 200 | B1 date, B2 synthetic TERMINATION, B3 TRANSFER, B4 empty mode null, B5 UUID, B6 null на synthetic TERMINATION без орг |
| `connectorapi_probe_subscription_gone.bsl` | 200 | `subscription_exists: false` |
| `connectorapi_qa_probe_employee_termination.bsl` | 200 | ПВХ B8a/B8c, B6 edge, empty org → Неопределено, B8b absent |

## Критерии приёмки

| ID | Вердикт | Комментарий |
|----|---------|-------------|
| B1 | ок | `_СотрПриемУвольнение` дата заполнена на данных selfcheck |
| B2 | ок | TERMINATION (synthetic: нет живого сценария «Увольнение» без перехода на VM) |
| B3 | ок | TRANSFER, сотрудник Каминская А.В. |
| B4 | ок | пустой режим → `null` |
| B5 | ок | UUID `4f5c6e57-5bf4-4abe-a732-dc6e94c7c6ae` |
| B6 | ок* | пустая орг → `null`; *edge: режим Увольнение + заполненная орг → UUID (см. minor) |
| B7 | ок | `ххJSON_edp_incoming_employee`: после `termination_reason` → `termination_type` → `transfer_organization_edp_id` |
| B8a | ок | ПВХ орг: `ЗаполнятьОбязательно` + зависимость «Равно» / «Переход в организацию» |
| B8b | вне scope | снято владельцем / тимлидом; подписки нет |
| B8c | ок | режим обязателен; зависимость орг только на переход (запись без орг при Увольнение допустима типовым контролем) |
| B9 | ок | helpers читают `_ДРеквизит` + `ПолноеНаименование`; Fill* / `_EDP_ID_1C_link` на пути transfer нет |

## Чеклисты

- общий QA: 9/10 (интерактивная запись формы Увольнения не прогонялась; конфиг ПВХ + CheckFilling-зависимости сверены кодом)
- эталон connector REVIEW-CHECKLIST QA-smoke: 4/5 (token/неактивное правило не трогали — вне зоны изменений)

## Дефекты

1. [minor] B6 формулировка ТЗ vs алгоритм архитектуры  
   шаги: serialize при режиме «Увольнение» и всё ещё заполненной `Увольнение_ОрганизацияПерехода` (synthetic QA probe)  
   ожидание по ТЗ B6: `transfer_organization_edp_id` = null  
   факт / архитектура: UUID из `ПолноеНаименование`  
   решение QA: не блокер; реализация следует архитектуре и резолюции CR; эскалация аналитику на правку формулировки B6

## Негативные кейсы

- пустая орг перехода → `Неопределено` (не `""`) — ок  
- нет подписки B8b — ок  
- неизвестный непустой режим → `TERMINATION` (по архитектуре) — принято

## Возврат

- аналитику: уточнить B6 в ТЗ (null только при пустой орг, либо гасить transfer при режиме Увольнение)
- архитектору: нет
- разработчику: нет
