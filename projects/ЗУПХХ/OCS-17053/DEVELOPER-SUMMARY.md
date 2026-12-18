# OCS-17053 — DEVELOPER-SUMMARY (rev.2)

**Дата:** 29.09.2026 03:25:52 (Europe/Moscow)  
**Роль:** разработчик  
**Jira:** https://jira.hh.ru/browse/OCS-17053  
**Вход:** `20260929_031334_OCS-17053_ARCHITECT-FORWARD-DEVELOPER-inline-drekvizit-reverse.md`  
**Форвард code review:** `20260929_032552_OCS-17053_DEVELOPER-FORWARD-CODEREVIEW-inline-drekvizit-reverse.md`

## Что сделано (rev.2 / ADR-2)

1. Model `management_units.is_closed`: Expression → `_ДРеквизит(Объект.Ссылка.ПолучитьОбъект(), "СтруктураПредприятия_Закрыто") = Истина`; reverse → `, _ДРеквизитУстановить(Объект, "СтруктураПредприятия_Закрыто", ЗначениеСвойства = Истина, Кэш)`.
2. Удалён `_СтруктураПредприятияIsClosed` из `ххИнтеграцияEDP` (EXTCODE с `// было:` / `// стало:` пусто).
3. Selfcheck: без helper; inline `_ДРеквизит`, reverse через `_ДРеквизитУстановить` (true/false/null), serialize true/false, регрессия, probe отсутствия helper.
4. Create / миграция / JSON — as-is (не трогались). Runbook: строка про helper → inline Model.

## Изменённые файлы (rev.2)

| Файл | Действие |
|------|----------|
| `hrm_dev/CommonTemplates/ххModel_edp_incoming_structure/Ext/Template.xml` | Expression + reverse `is_closed` |
| `hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` | удаление helper |
| `OCS-17053/connectorapi_selfcheck_is_closed.bsl` | selfcheck rev.2 |
| `OCS-17053/listfile_partial_load_ocs17053.txt` | Module + Model |
| `OCS-17053/RUNBOOK-перевыгрузка-management-units.md` | предусловие без helper |

## Самопроверка connectorapi

| | |
|--|--|
| Профиль | `hhhrm_vm` (`hhhrm_31_karasev`) |
| Partial load | 29.09.2026, `vm_partial_load_config.sh --profile dev --listfile OCS-17053/listfile_partial_load_ocs17053.txt`, DESIGNER exit=0, UpdateDBCfg ok |
| Selfcheck | `code: 200`, `ok: true` |

Checks: `pvh_found`, `helper_absent`, `inline_drekvizit_true/false`, `reverse_set_true/false`, `reverse_set_null_as_false`, `reverse_restored`, `serialize_true/false`, `regression_is_delete/start_date/end_date`, `empty_date_sample`.

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
./scripts/vm_partial_load_config.sh --profile dev \
  --listfile ~/Documents/Cursor/ЗУПХХ/OCS-17053/listfile_partial_load_ocs17053.txt

env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_vm --timeout 300 code-file OCS-17053/connectorapi_selfcheck_is_closed.bsl
```

## Чеклист

- [x] Expression/reverse Model по ADR-2
- [x] Helper удалён (имя `_СтруктураПредприятияIsClosed` только в комментариях `// было:`)
- [x] Extract / Form / Process_Entity / is_active / подписка — не трогались
- [x] EXTCODE без `}` после email; было/стало при удалении
- [x] Самопроверка connectorapi 200
- [x] Форвард code review (не звать QA по старому `…030531…`)
