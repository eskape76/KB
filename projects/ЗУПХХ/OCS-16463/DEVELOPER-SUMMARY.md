# OCS-16463 / HRT-532 — developer summary

Jira: https://jira.hh.ru/browse/OCS-16463  
Дата: 30.06.2026

---

## Итерация: fix D1 — почасовая АП1 (ПН.Размер vs periodica 800)

**Форвард code review:** `20260630_135937_OCS-16463_DEVELOPER-FORWARD-CODEREVIEW-ap1-hourly-fix.md`  
**Вход:** `20260630_135118_OCS-16463_QA-FORWARD-DEVELOPER-ap1-hourly-fix.md`

### Продукт

- `hrm_dev`: добавлены `_ПривестиСтрокиCompensationPlanКОтчету` и вызов из `_ИзвлечьПлановыеНачисления` (ADR-003, ранее только в `hrm_dubai`)
- Ветка `ЭтоПочасовая`: `Размер = НачальноеЗначение` (`ПН.Размер`, не periodica)
- `hrm_dubai`: без изменений (fix уже был)

### Partial load

Listfile: `partial_load_module_only_listfile.txt`.  
Профиль: `dev` → `hhhrm_31_karasev` (30.06.2026).

### Самопроверка connectorapi

| Скрипт | Профиль | до | после |
|--------|---------|-----|-------|
| `connectorapi_hh_serialize_vs_report.bsl` | hhhrm_vm | report_fail **66** | report_fail **0**, e2e_plan_fail **0**, report_ok **1805** |

Команда:

```bash
python3 ../v8_SelfStorage_Acc/scripts/connectorapi_1c.py --profile hhhrm_vm --timeout 600 \
  code-file OCS-16463/connectorapi_hh_serialize_vs_report.bsl
```

Preprod: не прогонялся (нужен partial load admin на `preprod_hhhrm.31`).

### Передача code review

```
OCS-16463 codereview
@knowledgebase/team/crew/codereview/PROMPT.md
@ЗУПХХ/OCS-16463/20260630_135937_OCS-16463_DEVELOPER-FORWARD-CODEREVIEW-ap1-hourly-fix.md
```

---

## Итерация: ADR-007 v1.1 — фильтр unused в staff_unit.bonus

**Форвард code review:** `20260630_013555_OCS-16463_DEVELOPER-FORWARD-CODEREVIEW-ap3-bonus-unused-filter.md`  
**Вход:** `20260630_120000_OCS-16463_ARCHITECT-FORWARD-DEVELOPER-adr007-bonus-semantics.md`

### Продукт

- `_ИзвлечьПремированияШРДляСериализации(Объект, Кэш)` — extract + отбор `БольшеНеИспользуется = Ложь`
- Макет `ххModel_edp_incoming_compensation`: `staff_unit.bonus` → helper
- Зеркало: `hrm_dev`, `hrm_dubai`, EXTCODE OCS-16463

### Partial load

Listfile: `partial_load_ap3_bonus_filter_listfile.txt` (модуль + макет).  
Профили: `dev` (hhhrm_31_karasev), `dubai` (hhhrm_dubai_karasev) — ok.

### Самопроверка connectorapi

| Скрипт | Профиль | e2e_bonus_fail |
|--------|---------|----------------|
| `connectorapi_hh_bonuses_vs_report.bsl` | hhhrm_vm | **0** (2359 ok, 1440 positions) |
| `connectorapi_dubai_bonuses_vs_report.bsl` | hhhrm_dubai_vm | **0** (74 ok) |

Дополнительно: `connectorapi_hh_bonuses_vs_report.bsl` — group-by-key sum compare (ADR-007 п.5, duplicate active same bonus_type).

### Передача code review

```
OCS-16463 codereview
@knowledgebase/team/crew/codereview/PROMPT.md
@ЗУПХХ/OCS-16463/20260630_013555_OCS-16463_DEVELOPER-FORWARD-CODEREVIEW-ap3-bonus-unused-filter.md
```

---

## Предыдущие итерации

См. историю ниже (history Layer B, ADR-006 HH contour, ADR-005 Dubai pass).
