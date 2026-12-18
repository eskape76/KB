# OCS-17171 — ProcessPackage encryptionTool (stage)

**Дата:** 14.12.2026  
**ИБ:** `hhhrm_31_karasev_stage`  
**Хранилище:** `http://repository.profaliance.ru/8.5.1.1302/conf.1ccr/hhhrm_31_karasev_stage`  
**Пользователь:** `icpm-vm-esk02@hhhrm_31_karasev_stage`  
**UpdateDBCfg:** не выполнялся

## Изменение

`ОбщийМодуль.ххИнтеграцияEDP`:

1. `ProcessPackage` — читает `encryptionTool` из произвольного параметра сценария, кладёт в `СтруктураСессии.ШифрованиеИнструмент`
2. `Process_Entity` — копирует в кэш десериализации

## Артефакты

| Что | Файл |
|-----|------|
| Objects | [objects_lock_ocs17171_encryptionTool_process.xml](./objects_lock_ocs17171_encryptionTool_process.xml) |
| Listfile | [listfile_partial_load_ocs17171_encryptionTool_process.txt](./listfile_partial_load_ocs17171_encryptionTool_process.txt) |
| Script | [stage_repo_op_encryptionTool_process_20261214.sh](./stage_repo_op_encryptionTool_process_20261214.sh) |

## Комментарий commit

```
OCS-17171: ProcessPackage encryptionTool в кэш десериализации (как CreatePackageEDP)
```

## Результат

- Lock: exit 0, объект захвачен
- Partial load: exit 0, без `/UpdateDBCfg`
- Commit: объект помещен (exit 0)
