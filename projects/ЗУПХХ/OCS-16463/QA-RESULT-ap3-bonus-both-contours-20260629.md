# OCS-16463 — QA result (АП1 + АП2 + АП3, оба контура)

**Дата:** 29.06.2026  
**Профили:** `hhhrm_vm`, `hhhrm_dubai_vm`  
**Предусловие:** partial load listfile `partial_load_ap3_bonus_filter_listfile.txt` (модуль + макет) на обе karasev-ИБ  
**Входной форвард:** `20260630_020000_OCS-16463_CODEREVIEW-FORWARD-QA-ap3-full-regression-both-contours.md`  
**ADR:** ADR-007 v1.1

---

## Итог

| Тест | HH | Dubai |
|------|-----|-------|
| АП1 `report_fail` / `e2e_plan_fail` | **0** / **0** (ok 1805) | **0** / **0** (ok 74) |
| АП2 `history_event_fail` | **0** (ok 3396) | **0** (ok 198) |
| АП3 `e2e_bonus_fail` | **0** (ok 2359) | **0** (ok 74) |

**Spot-check HH:** директор екатеринбургского филиала — `json_bonus_count=2` (YEARLY + QUARTERLY), `extract_full=4`, `extract_serial=2`, pass.

**Вердикт:** pass, оба контура, регресс АП1/АП2 не хуже базы 29.06.2026.

---

## Partial load

| ИБ | Команда | Статус | Время |
|----|---------|--------|-------|
| `hhhrm_31_karasev` | `vm_partial_load_config.sh --profile dev` | ok, UpdateDBCfg | ~30 s |
| `hhhrm_dubai_karasev` | `vm_partial_load_config.sh --profile dubai` | ok, UpdateDBCfg | ~30 s |

Объекты: `ххИнтеграцияEDP` (Module.bsl), `ххModel_edp_incoming_compensation` (Template.xml).

---

## Прогоны

### HH (`hhhrm_vm`)

| Скрипт | code | Метрики | Время |
|--------|------|---------|-------|
| `connectorapi_hh_serialize_vs_report.bsl` | 200 | report_ok=1805, report_fail=0, e2e_plan_fail=0 | ~87 s |
| `connectorapi_hh_history_vs_report_date_slice.bsl` | 200 | history_event_ok=3396, history_event_fail=0 | ~175 s |
| `connectorapi_hh_bonuses_vs_report.bsl` | 200 | positions=1440, e2e_bonus_ok=2359, e2e_bonus_fail=0 | ~38 s |

### Dubai (`hhhrm_dubai_vm`)

| Скрипт | code | Метрики | Время |
|--------|------|---------|-------|
| `connectorapi_dubai_serialize_vs_report.bsl` | 200 | report_ok=74, report_fail=0, e2e_plan_fail=0 | ~8 s |
| `connectorapi_history_vs_report_date_slice.bsl` | 200 | history_event_ok=198, history_event_fail=0 | ~14 s |
| `connectorapi_dubai_bonuses_vs_report.bsl` | 200 | e2e_bonus_ok=74, e2e_bonus_fail=0; layer B: report_employee_mismatch=29 (не blocker) | ~7 s |

---

## Spot-check ADR-007 п.1 (HH)

Позиция: **Директор екатеринбургского филиала ООО "Хэдхантер"**  
UUID: `42b35452-a9eb-11e8-914e-005056966bbe`

| Источник | Строк | Детали |
|----------|-------|--------|
| `_ИзвлечьПремированияШР` (full) | 4 | YEARLY/QUARTERLY × active/unused |
| `_ИзвлечьПремированияШРДляСериализации` | 2 | только active |
| JSON `staff_unit.bonus` | 2 | YEARLY 1003705.28, QUARTERLY 376389.48 |

До fix (29.06 blocker): 4 строки в JSON, unused с amount=0.

---

## Регресс vs база 29.06.2026

| АП | Контур | База ok | Прогон ok | fail |
|----|--------|---------|-----------|------|
| АП1 | HH | 1805 | 1805 | 0 |
| АП2 | HH | 3396 | 3396 | 0 |
| АП1 | Dubai | 74 | 74 | 0 |
| АП2 | Dubai | 198 | 198 | 0 |
| АП3 | HH | fail 116 (до fix) | ok 2359 | 0 |
| АП3 | Dubai | fail 2 (до fix) | ok 74 | 0 |

---

## Замечания (не blocker)

1. Dubai АП3: `report_employee_mismatch=29` — ожидаемо по ADR-007 слой B (база оклада).
2. HH e2e: `e2e_bonus_ok=2359` считает уникальные ключи `(bonus_type_1c_id|period)`, не строки extract (новая база после group-by-key).
3. Code review minor: Dubai e2e per-row vs HH group-by-key — pass сейчас; при fail эскалация разработчику.

---

## Форвард тимлиду

`20260629_240000_OCS-16463_QA-FORWARD-TEAMLEAD-ap3-bonus-both-contours.md`
