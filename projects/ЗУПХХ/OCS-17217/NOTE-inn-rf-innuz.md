# OCS-17217: inn РФ / AI ИННУз

## Контракт

| Поле | УЗ serialize | УЗ deserialize | РФ serialize | РФ deserialize |
|---|---|---|---|---|
| root `inn` | ДР `РеквизитРФИНН` (`_ДРеквизитРФИНН`) | в ДР `РеквизитРФИНН` (ПВХ auto) | `ФизическиеЛица.ИНН` | `ФизическиеЛица.ИНН` |
| AI `ИННУз` | `ФизическиеЛица.ИНН` | `ФизическиеЛица.ИНН` | `ГражданствоФизическихЛиц.ИНН` (срез) | в `ГражданствоФизическихЛиц.ИНН` |

ПВХ: идентификатор для формул `РеквизитРФИНН`, создаётся `_ВладелецСвойстваРеквизитРФИНН` при первом обращении.

## Файлы

- `ххИнтеграцияEDP`: `_ВладелецСвойстваРеквизитРФИНН`, `_ДРеквизитРФИНН*`, `_ИННВСтранеГражданства*`
- `ххModel_edp_incoming_individual_Узбекистан`: `inn`
- `ххModel_edp_incoming_employee_additional_info_{Узбекистан,Россия}` + JSON: `ИННУз`
- smoke: `scripts/edp_setup/qa_uz_smoke_inn_rf_innuz.bsl`, `qa_rf_smoke_innuz_citizenship.bsl`

## Load

`partial_load_listfile_inn_rf_innuz_filepaths.txt` + `admin_load_updcfg_ocs17217_inn_rf_innuz.sh`  
догрузка строк макета: `partial_load_listfile_innuz_rowfix_filepaths.txt`
