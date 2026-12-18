# OCS-17171 — результат QA (ADR-002 grade bypass)

**Jira:** https://jira.hh.ru/browse/OCS-17171  
**Дата:** 05.11.2026 (Europe/Moscow)  
**Вход:** [20261105_023012_OCS-17171_CODEREVIEW-FORWARD-QA-grade-bypass-obmen-zagruzka.md](./20261105_023012_OCS-17171_CODEREVIEW-FORWARD-QA-grade-bypass-obmen-zagruzka.md)  
**Резолюция CR:** передаю QA  
**Addendum:** [ARCHITECT-tz-addendum-grade-bypass-obmen-zagruzka.md](./ARCHITECT-tz-addendum-grade-bypass-obmen-zagruzka.md)  
**База:** `hhhrm_31_karasev` / профиль `hhhrm_vm`  
**Скрипт приёмки:** [connectorapi_qa_grade_bypass_acceptance.bsl](./connectorapi_qa_grade_bypass_acceptance.bsl)  
**Лог:** [connectorapi_qa_grade_bypass_acceptance.out](./connectorapi_qa_grade_bypass_acceptance.out)

**Переименуй чат в `OCS-17171 qa`.**

---

## Резолюция: готово к приёмке

Круг ADR-002 закрыт на `hhhrm_vm`: CREATE/UPDATE incomplete `grade` через Process без 500, `edp_id` в РС, регресс band/FA ок. Гейт не-grade и «не prod» подтверждены статикой + контекстом ИБ. Prod OFF живьём не гонялся (нет prod в этом круге) — по ТЗ ожидаемо.

---

## Покрытие критериев приёмки (addendum)

| КП | Результат | Комментарий |
|----|-----------|-------------|
| 1 CREATE grade incomplete на не-рабочей ИБ | ок | code 200, имя совпало, `edp_id … registered`, нет IGNORED as External |
| 2 meaningful UPDATE grade | ок | code 200, имя `…-UPD`, без 500 ПередЗаписью/FillChecking |
| 3 helper не на не-ххГрейды / prod OFF | ок (смысл + статика) | VM: Srvr=`ubuntu` Ref=`hhhrm_31_karasev` ≠ const `1c-prod-app-01`/`hhhrm.31`; band CREATE без Загрузка; в helper гейт типа + `ЭтоРабочаяИнформационнаяБазаПоКонстантам`, нет `ЭтоРабочаяБаза()` |
| 4 регресс band (и FA) | ок | band CREATE 200; FA CREATE 200 |
| 5 diff scope | ок | только `ххИнтеграцияEDP`; `ОбменДанными.Загрузка=Истина` в helper (+ исторический РС ~1795); вызовы Process_Entity + 2 в `_ДесериализоватьПодчиненные`; нет правок `ххГрейды`/wiki/`ххJSON`/Params |

---

## Негативные / доп. кейсы

| Кейс | Результат |
|------|-----------|
| N1 direct write grade без Загрузка | fail as expected («Не удалось записать: Грейды») — bypass нужен и не глобален |
| N2 UPDATE same | 200, «NOT updated because it's the same» |
| N3 FA CREATE | 200 |
| N4 пустой `edp_id` | 500, `edp_id '' format error, must be string(36)` |

---

## Чеклисты

- общий QA: 15/17 (2 N/A: отказ внешней сети/токена для этого diff; RLS не затронут)
- connector smoke: 1/5 применимых happy-path с протоколом; token/rule/JSON round-trip/Duration — N/A (API слой не трогали)

---

## Дефекты

Нет blocker / major / minor по кругу ADR-002.

Техдолг (не дефект кода этого круга, зафиксирован в ADR): дырявые грейды на dev/preprod до расширения контракта; data-align / сигнал Мураду — после приёмки по решению тимлида/владельца.

---

## Прогон

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_vm code-file OCS-17171/connectorapi_qa_grade_bypass_acceptance.bsl
```

`успех: true`, `code: 200`.
