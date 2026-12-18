# OCS-17150 — захват, мерж, partial load, commit в stage (SKD perf)

**Дата:** 25.11.2026  
**ИБ:** `hhhrm_31_karasev_stage`  
**Хранилище:** `http://repository.profaliance.ru/8.5.1.1302/conf.1ccr/hhhrm_31_karasev_stage`  
**Пользователь:** `icpm-vm-esk02@hhhrm_31_karasev_stage`  
**Платформа:** `8.5.1.1302`  
**UpdateDBCfg:** не выполнялся

## Скоуп мержа

`hrm_dev` → `conf_hhhrm_31_karasev_stage` (только Module.bsl):

1. `ОбщийМодуль.КоннекторМодульKafka` — `МассивОбъектов` в Кэш; `CreatePackageEDP` Экспорт + `ФормироватьПакет`
2. `ОбщийМодуль.ххИнтеграцияEDP` — InList-фильтр СКД по batch; кэш `ДанныеОтчетаПоПремиямСКД` в `СтруктураСессии.Кэш`

## Артефакты

| Что | Файл |
|-----|------|
| Objects | [objects_lock_ocs17150_skd_perf_stage_20261125.xml](./objects_lock_ocs17150_skd_perf_stage_20261125.xml) |
| Listfile | [listfile_partial_load_ocs17150_skd_perf_stage_20261125.txt](./listfile_partial_load_ocs17150_skd_perf_stage_20261125.txt) |
| Script | [stage_repo_op_skd_perf_20261125.sh](./stage_repo_op_skd_perf_20261125.sh) |
| Lock log | [ocs17150_skd_perf_stage_lock_20261125.log](./ocs17150_skd_perf_stage_lock_20261125.log) |
| Load log | [ocs17150_skd_perf_stage_load_20261125.log](./ocs17150_skd_perf_stage_load_20261125.log) |
| Commit log | [ocs17150_skd_perf_stage_commit_20261125.log](./ocs17150_skd_perf_stage_commit_20261125.log) |

## Комментарий commit

```
OCS-17150: SKD compensation perf — batch InList по МассивОбъектов, кэш ДанныеОтчетаПоПремиямСКД в СтруктураСессии.Кэш, CreatePackageEDP Экспорт + ФормироватьПакет
```

## Результат

- Lock: оба модуля захвачены (exit 0)
- Partial load: exit 0, без `/UpdateDBCfg`
- Commit: оба объекта помещены (exit 0)
