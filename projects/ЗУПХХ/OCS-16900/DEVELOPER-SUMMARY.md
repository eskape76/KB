# OCS-16900 — DEVELOPER-SUMMARY (reference global)

**Jira:** https://jira.hh.ru/browse/OCS-16900  
**Дата:** 04.08.2026 (Europe/Moscow)  
**Эталон:** `hrm_dev`  
**Статус:** реализовано; залито на `hhhrm_vm`; selfcheck ok → code review

**Форвард CR:** `OCS-16900/20260804_010405_OCS-16900_DEVELOPER-FORWARD-CODEREVIEW-reference-global.md`

---

## Изменённые / созданные файлы

| Файл | Действие |
|------|----------|
| `hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` | helpers office; менеджеры FA/PG/RC/office; `position_level` → `ххУровеньДолжности`; global-флаги |
| `hrm_dev/CommonTemplates/ххModel_edp_incoming_reference/Ext/Template.xml` | ветки FA/PG/RC/office; даты `position_level`; stub `positions.description`; Params global |
| `hrm_dev/CommonTemplates/ххJSON_edp_incoming_reference` | контракт уже был в git; дозалит на VM |
| `hrm_dev/InformationRegisters/ххИдентификаторыEDP.xml` | −`ххУровениДолжностей`; +`ххУровеньДолжности`, FA, PG, RC |
| `OCS-16900/connectorapi_cleanup_xxIdentifikatoryEDP_staryj_uroven.bsl` | ADR-001 cleanup |
| `OCS-16900/connectorapi_reference_global_selfcheck.bsl` | самопроверка |
| `OCS-16900/listfile_partial_load_ocs16900.txt` | listfile (module+Model+JSON+РС) |

`hrm_coz` / `hrm_dubai` — не трогал.

---

## Ключевые решения

1. Менеджеры / global — явный `СтрНайти` по полным именам сущностей.
2. office — extract + find-only ПВХ `Территория` + ЖР; Params `name` через `_ЗаполнитьВладельцаИРеквизит`.
3. FA/PG/RC/`position_level` — `_ИзвлечьСсылки` + `СериализоватьРекурсивно`; даты `_Дата`; RC `Коэффицент`.
4. `positions.description` — Expression `""` (ADR-003).
5. РС — тип старого каталога убран; 9 записей сняты до UpdateDBCfg.

---

## Самопроверка connectorapi

Профиль: `hhhrm_vm` (`hhhrm_31_karasev`), 04.08.2026.

| Шаг | Результат |
|-----|-----------|
| cleanup старых РС | `найдено: 9`, `удалено: 9` |
| partial load module+Model+РС | DESIGNER exit=0, UpdateDBCfg ok |
| partial load `ххJSON` | ok (на ИБ был старый контракт без FA/dates/description) |
| selfcheck | `успех: true` |

Метрики selfcheck: `serialize_fa_count=6`, `serialize_office_count=14`, `serialize_level_count=35`, `positions_description_stub=true`, `position_level_dates=true`, `рс_тип_старый_отсутствует=true`, `grade_local=true`.

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_vm code-file OCS-16900/connectorapi_reference_global_selfcheck.bsl
```

---

## Чеклист разработчика

- [x] Запросы 1.7
- [x] `|` в многострочных литералах
- [x] EXTCODE формат OCS-16900
- [x] Без `Process_Entity` / find-or-create `Территория`
- [x] Selfcheck connectorapi после загрузки
