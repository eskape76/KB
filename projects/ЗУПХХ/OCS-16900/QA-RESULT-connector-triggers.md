# OCS-16900 — результат QA (connector triggers / макет 20260803)

**Jira:** https://jira.hh.ru/browse/OCS-16900  
**Дата:** 04.08.2026 (Europe/Moscow)  
**Вход:** `20260804_022734_OCS-16900_CODEREVIEW-FORWARD-QA-connector-triggers.md`  
**Резолюция CR:** передаю QA  
**База:** `hhhrm_31_karasev` / `hhhrm_vm`  
**Скрипт:** `OCS-16900/connectorapi_qa_connector_triggers_acceptance.bsl`  
**Лог:** `OCS-16900/connectorapi_qa_connector_triggers_acceptance.out`

**Переименуй чат в `OCS-16900 qa`.**

---

## Резолюция: готово к приёмке

Критерии ТЗ §1–9 закрыты на `hhhrm_vm`. Blocker/major нет.  
Живой produce в Kafka-брокер не проверялся: цепочка preprocess/criteria + serialize с `objectPrefixies`/`objectStack` (тот же путь, что `КоннекторМодульKafka` до produce).

---

## Покрытие критериев приёмки

| КП | Результат | Комментарий |
|----|-----------|-------------|
| 1 макет в обработке | ок | `КоннекторНастройкиEDP_Settings_20260803` в МД |
| 2 импорт / параметры участника | ок | FA/PG/RC/level есть; `ххУровениДолжностей` = 0; office preprocess есть |
| 3 0× старый в JSON макета | ок | 0 вхождений |
| 4 FA → body.functional_area | ок | count=1, name=Business Support |
| 5 PG/RC/level ветки | ок | count=1 каждая; RC с coefficient; level с start_date |
| 6 ЗСО role → position_role | ок | prefix + criteria + serialize count=1 |
| 7 ЗСО office → office_affiliation | ок | prefix office; serialize без position_role |
| 8 чужой ЗСО | ок | Город пребывания: prefix=""; criteria=false |
| 9 diff только reference | ок | закрыто CR + файловая статика |

---

## Прогон

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_vm --timeout 300 \
  code-file OCS-16900/connectorapi_qa_connector_triggers_acceptance.bsl
```

Итог: `успех=true`.

На VM выполнен точечный импорт участника `edp_incoming_reference` из макета (данные записались). Полный импорт всех участников UI не делался.

---

## Негативные кейсы

1. Чужой ЗСО (`ГородПребывания`) — criteria Ложь, prefix пустой (АП8).
2. Office serialize с prefix `office_affiliation` не заполняет `position_role`.
3. (наблюдение) Запись участника коннектора без `skipEventSubscription` может дать HTTP 500 в scenario-обёртке; параметры при этом сохраняются. Для импорта UI/admin — учитывать.

---

## Чеклисты

- общий QA: **13/15** (безопасность/роли N/A)
- эталон connector smoke: **2/5** применимых (happy-path serialize + параметры; token/Duration вне scope)

---

## Дефекты

Нет blocker/major.

Minor / наблюдение (не блокирует):

1. [minor] Импорт участника через `Записать()` из connectorapi без `skipEventSubscription` падает в обёртке scenario (`Object field not found (code)`), данные при этом пишутся.

---

## Возврат

- аналитику: —
- архитектору: —
- разработчику: —

---

## Связанные файлы

- `ARCHITECT-tz-connector-triggers-reference.md`
- `ADR-004-zso-preprocess-role-office-branch.md`
- `DEVELOPER-SUMMARY-connector-triggers.md`
- `20260804_022734_OCS-16900_CODEREVIEW-FORWARD-QA-connector-triggers.md`
- `connectorapi_qa_connector_triggers_acceptance.bsl`
