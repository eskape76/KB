# OCS-17171 — захват + partial load в stage (без помещения)

**Дата:** 10.11.2026  
**ИБ:** `hhhrm_31_karasev_stage`  
**Хранилище:** `http://repository.profaliance.ru/8.5.1.1302/conf.1ccr/hhhrm_31_karasev_stage`  
**Пользователь храна:** `icpm-vm-esk02@hhhrm_31_karasev_stage`  
**UpdateDBCfg:** не выполнялся  
**Commit:** не выполнялся

## 1. Захват

Файл: `OCS-17171/objects_lock_ocs17171_stage.xml`  
Лог: `OCS-17171/ocs17171_stage_lock.log`

Захвачены:
- ОбщийМодуль.ххИнтеграцияEDP
- ОбщийМакет.ххModel_edp_incoming_reference
- ОбщийМакет.ххJSON_edp_incoming_reference

Результат: успешно (exit 0).

## 2. Partial load

Каталог XML: `conf_hhhrm_31_karasev_stage/`  
Listfile: `OCS-17171/listfile_partial_load_ocs17171_stage.txt` (6 файлов)  
Лог: `OCS-17171/ocs17171_stage_partial_load.log`

Результат: успешно (exit 0). `/UpdateDBCfg` не вызывался.

## Стоп

Ждём проверку владельца. Помещение (`ConfigurationRepositoryCommit`) — только по отдельной команде.
