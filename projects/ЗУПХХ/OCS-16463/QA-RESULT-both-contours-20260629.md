# OCS-16463 — QA result (оба контура)

**Дата:** 29.06.2026  
**Профили:** `hhhrm_vm`, `hhhrm_dubai_vm`  
**Предусловие:** partial load `ххИнтеграцияEDP/Ext/Module.bsl` на обе karasev-ИБ

---

## Итог

| Тест | HH | Dubai |
|------|-----|-------|
| АП1 `report_fail` | **0** (ok 1805) | **0** (ok 74) |
| АП2 `history_event_fail` | **0** (ok 3396) | **0** (ok 198) |

**Вердикт:** pass, оба контура.

---

## Прогоны

### HH (`hhhrm_31_karasev`)

- `connectorapi_hh_serialize_vs_report.bsl` — ~83 s
- `connectorapi_hh_history_vs_report_date_slice.bsl` — ~178 s (timeout 900)

### Dubai (`hhhrm_dubai_karasev`)

- `connectorapi_dubai_serialize_vs_report.bsl` — ~9 s
- `connectorapi_history_vs_report_date_slice.bsl` — ~10 s

---

## Регресс history (HH)

До патча 29.06: `history_event_fail = 40` (ЭВМ 2023-01-01, 1× СН, 1× ОВКЧС).

После патча: `history_event_fail = 0`.

Spot-check: Зубко, `02499518` @ 2023-01-01 — `new_amount=500` (было 0).

---

## Форвард тимлиду

`20260629_231500_OCS-16463_QA-FORWARD-TEAMLEAD-acceptance-both-contours.md`
