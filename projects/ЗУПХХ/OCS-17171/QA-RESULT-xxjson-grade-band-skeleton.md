# OCS-17171 — результат QA (ххJSON grade/band + Model/helper)

**Jira:** https://jira.hh.ru/browse/OCS-17171  
**Дата:** 10.11.2026 (Europe/Moscow)  
**Вход:** [20261110_013844_OCS-17171_CODEREVIEW-FORWARD-QA-xxjson-grade-band-skeleton.md](./20261110_013844_OCS-17171_CODEREVIEW-FORWARD-QA-xxjson-grade-band-skeleton.md)  
**Резолюция CR:** передаю QA  
**ТЗ:** [ARCHITECT-tz-addendum-xxjson-grade-band.md](./ARCHITECT-tz-addendum-xxjson-grade-band.md), [ARCHITECT-tz-addendum-grade-band-contract-expand.md](./ARCHITECT-tz-addendum-grade-band-contract-expand.md)  
**База:** `hhhrm_31_karasev` / профиль `hhhrm_vm`  
**Скрипт приёмки:** [connectorapi_qa_xxjson_grade_band_acceptance.bsl](./connectorapi_qa_xxjson_grade_band_acceptance.bsl)  
**Лог:** [connectorapi_qa_xxjson_grade_band_acceptance.out](./connectorapi_qa_xxjson_grade_band_acceptance.out)

**Переименуй чат в `OCS-17171 qa`.**

---

## Резолюция: готово к приёмке

На `hhhrm_vm` закрыты критерии обоих addendum: serialize grade/band с полным хвостом ключей (порядок = ФТ-J3/J4), пустая дата → `""`, вилки сырые числа; CREATE/UPDATE grade с FA/PG/level + флаг актуализации; CREATE/UPDATE band с датами без флага; регресс FA/PG/level/positions/RC и Process FA. Blocker/major/minor нет.

---

## Покрытие критериев приёмки

### Addendum ххJSON

| КП | Результат | Комментарий |
|----|-----------|-------------|
| 1 Diff скелет = ФТ-J3/J4 | ок | CR + статика макета; старые ключи as-is |
| 2 Serialize новые поля / пустая дата / вилки | ок | keys grade/band совпали; `end_date=""`; `minimum_value` Тип Число = 1600 |
| 3 Model/helper без переписывания | ок | Params grade.name с вложением helper; band без флага |

### Addendum Model/helper

| КП | Результат | Комментарий |
|----|-----------|-------------|
| 1 CREATE grade полный набор | ок | 200, edp registered, FA link ok, даты/вилки/number/range_type |
| 2 UPDATE действующего grade | ок | 200, имя `-UPD`, min 1600, без «уже действует» |
| 3 CREATE/UPDATE band даты, без флага | ок | даты пишутся; Model: band.name без `_УстановитьЗаписьИзАктуализации` |
| 4 Serialize (см. ххJSON КП2) | ок | |
| 5 Регресс FA/PG/RC/level/positions | ок | counts FA=10 PG=40 level=36 positions=1967 RC=12; FA Process CREATE 200 |
| 6 Diff scope (CR) | ок | опираемся на резолюцию CR; ObjectModule/шифр вне diff |

Примечание: ключ `office` в `edp_incoming_reference` отсутствует (нет в ххJSON/Model) — в регресс-проверке пакета не требовался.

---

## Негативные кейсы

| Кейс | Результат |
|------|-----------|
| N1 territory local | IGNORED as External, объект не создан |
| N2 пустой `edp_id` grade | 500, `edp_id '' format error, must be string(36)` |
| N3 повторный UPDATE band same | 200, без дублей/исключения |
| N4 FA CREATE smoke | 200, registered |

---

## Чеклисты

- общий QA: **14/17** (N/A: отказ сети/токена HTTP API; RLS; handoff создан)
- эталон connector QA smoke: **2/5** применимых (happy-path + JSON round-trip serialize); token / неактивное правило / Duration — N/A (API слой не трогали)

---

## Дефекты

Нет blocker / major / minor.

Вне круга (владелец): wiki / Kafka standard / сигнал Мураду; data-align ХХ→Дубай.

---

## Прогон

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_vm --timeout 300 \
  code-file OCS-17171/connectorapi_qa_xxjson_grade_band_acceptance.bsl
```

`успех: true`, `code: 200`.
