# OCS-17057 — захват, мерж, partial load, commit в stage

**Дата:** 12.11.2026  
**ИБ:** `hhhrm_31_karasev_stage`  
**Хранилище:** `http://repository.profaliance.ru/8.5.1.1302/conf.1ccr/hhhrm_31_karasev_stage`  
**Пользователь:** `icpm-vm-esk02@hhhrm_31_karasev_stage`  
**Платформа:** `8.5.1.1302`  
**UpdateDBCfg:** не выполнялся

## Скоуп мержа

Только п.1 OCS-17057 из `hrm_dev` (diff stage↔dev до мержа — ровно эти два места):

1. `ОбщийМодуль.ххИнтеграцияEDP` — `_connector_package`: Увольнение → `НачалоДня(Объект.ДатаУвольнения)+19*60*60` (EXTCODE)
2. `ОбщийМакет.ххModel_edp_incoming_employee` — `employee.termination_date` → `_Дата(_СотрКадровыеДанные(Объект, "ДатаУвольнения", Кэш))`

Чужой скоуп не переносился.

## Артефакты

| Что | Файл |
|-----|------|
| Objects | [objects_lock_ocs17057_stage.xml](./objects_lock_ocs17057_stage.xml) |
| Listfile | [listfile_partial_load_ocs17057_stage.txt](./listfile_partial_load_ocs17057_stage.txt) |
| Lock log | [ocs17057_stage_lock.log](./ocs17057_stage_lock.log) |
| Load log | [ocs17057_stage_partial_load.log](./ocs17057_stage_partial_load.log) |
| Commit log | [ocs17057_stage_commit.log](./ocs17057_stage_commit.log) |

## Комментарий commit

```
OCS-17057: termination_date = дата увольнения; postponed Увольнения на 19:00 даты приказа
```

## Результат

- Lock: оба объекта захвачены (exit 0)
- Partial load: exit 0, без `/UpdateDBCfg`
- Commit: объекты помещены (exit 0)
