# OCS-17282 — захват, мерж, partial load, commit в stage

**Дата:** 12.11.2026  
**ИБ:** `hhhrm_31_karasev_stage`  
**Хранилище:** `http://repository.profaliance.ru/8.5.1.1302/conf.1ccr/hhhrm_31_karasev_stage`  
**Пользователь:** `icpm-vm-esk02@hhhrm_31_karasev_stage`  
**Платформа:** `8.5.1.1302`  
**UpdateDBCfg:** не выполнялся

## Скоуп мержа

Только OCS-17282 из `hrm_dev` → `conf_hhhrm_31_karasev_stage`:

1. `ОбщийМодуль.ххИнтеграцияEDP` — `_ИзвлечьДоговорыГПХ`: `Возврат _УдалитьВетку(Объект, "Истина")`
2. `ОбщийМодуль.ххИнтеграцияEDP` — `СериализоватьРекурсивно`: реакция на `drop_branch` в ветке массива

## Артефакты

| Что | Файл |
|-----|------|
| Objects | [objects_lock_ocs17282_stage.xml](./objects_lock_ocs17282_stage.xml) |
| Listfile | [listfile_partial_load_ocs17282_stage.txt](./listfile_partial_load_ocs17282_stage.txt) |
| Lock log | [ocs17282_stage_lock.log](./ocs17282_stage_lock.log) |
| Load log | [ocs17282_stage_partial_load.log](./ocs17282_stage_partial_load.log) |
| Commit log | [ocs17282_stage_commit.log](./ocs17282_stage_commit.log) |

## Комментарий commit

```
OCS-17282: civil_law_contracts = null (drop_branch для массива; _ИзвлечьДоговорыГПХ глушит ветку)
```

## Результат

- Lock: `ОбщийМодуль.ххИнтеграцияEDP` захвачен (exit 0)
- Partial load: exit 0, без `/UpdateDBCfg`
- Commit: объект помещён (exit 0)
