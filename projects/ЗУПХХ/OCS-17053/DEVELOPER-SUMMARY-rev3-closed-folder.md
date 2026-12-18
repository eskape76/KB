# OCS-17053 — DEVELOPER-SUMMARY (rev.3, папка `_Закрытые`)

**Дата:** 28.10.2026  
**Jira:** https://jira.hh.ru/browse/OCS-17053  
**Supersedes:** канон ПВХ `СтруктураПредприятия_Закрыто` в Model (rev.2)

## Решение

Канон `management_units.is_closed` — `Объект.Ссылка.ПринадлежитЭлементу(Папка)`, где папка ищется по наименованию.

| Слой | Что |
|------|-----|
| Helper | `_СтруктураПредприятияЗакрыто(Объект, Кэш)` |
| Model | Expression = helper; Params пусто |
| Имя папки | дефолт `"_Закрытые"`; `Кэш["closedFolderName"]` — тихая опция (в preprocess не пишем) |

ПВХ в интеграции не используется; контрактный ключ `is_closed` остаётся.

## Файлы

| Файл | Действие |
|------|----------|
| `hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` | helper |
| `hrm_dev/CommonTemplates/ххModel_edp_incoming_structure/Ext/Template.xml` | Expression + пустой Params |
| `OCS-17053/connectorapi_selfcheck_is_closed.bsl` | selfcheck |
| `OCS-17053/listfile_partial_load_ocs17053.txt` | Module + Model |

## Заливка / проверка

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
./scripts/vm_partial_load_config.sh --profile dev \
  --listfile ~/Documents/Cursor/ЗУПХХ/OCS-17053/listfile_partial_load_ocs17053.txt

env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_vm --timeout 300 code-file \
  ~/Documents/Cursor/ЗУПХХ/OCS-17053/connectorapi_selfcheck_is_closed.bsl
```

Админам: скрыть или удалить доп. реквизит `СтруктураПредприятия_Закрыто` в UI.
