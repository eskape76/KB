# OCS-17053 — захват + dump + мерж в stage (без помещения)

**Дата:** 12.11.2026  
**ИБ:** `hhhrm_31_karasev_stage`  
**Хранилище:** `http://repository.profaliance.ru/8.5.1.1302/conf.1ccr/hhhrm_31_karasev_stage`  
**Пользователь храна:** `icpm-vm-esk02@hhhrm_31_karasev_stage`  
**UpdateDBCfg:** не выполнялся  
**Commit:** не выполнялся  
**Partial load после мержа:** не выполнялся

## 1. Захват

Файл: `OCS-17053/objects_lock_ocs17053_stage.xml`  
Лог: `OCS-17053/ocs17053_stage_lock.log`

Захвачен: `ОбщийМодуль.ххИнтеграцияEDP` (exit 0).

## 2. Partial dump ИБ → файлы

Listfile: `OCS-17053/listfile_dump_ocs17053_stage.txt`  
Лог: `OCS-17053/ocs17053_stage_dump.log`  
Цель: `conf_hhhrm_31_karasev_stage/CommonModules/ххИнтеграцияEDP*`

## 3. Мерж OCS-17053

Эталон: `hrm_dev/`  
В `_СтруктураПредприятияЗакрыто`: сама папка `_Закрытые` тоже `is_closed = true` (`Ссылка = СсылкаПапки Или ПринадлежитЭлементу`).

## Стоп

Ждём команду на partial load и/или помещение в хран.
