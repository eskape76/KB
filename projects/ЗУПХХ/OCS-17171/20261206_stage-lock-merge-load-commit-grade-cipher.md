# OCS-17171 — захват, мерж, partial load, commit в stage (шифрование вилок)

**Дата:** 06.12.2026  
**ИБ:** `hhhrm_31_karasev_stage`  
**Хранилище:** `http://repository.profaliance.ru/8.5.1.1302/conf.1ccr/hhhrm_31_karasev_stage`  
**Пользователь:** `icpm-vm-esk02@hhhrm_31_karasev_stage`  
**Платформа:** `8.5.1.1302`  
**UpdateDBCfg:** не выполнялся

## Скоуп мержа

Только OCS-17171 (шифр вилок) из `hrm_dev` → `conf_hhhrm_31_karasev_stage`:

1. `ОбщийМакет.ххModel_edp_incoming_reference` — Expression `_ЗашифроватьAES256` / Params `_РасшифроватьAES256` для `grade.minimum_value` / `average_value` / `maximum_value`
2. `ОбщийМакет.ххJSON_edp_incoming_reference` — вилки `"encrypted"` вместо `0.00`

Модуль `ххИнтеграцияEDP` не менялся.

## Артефакты

| Что | Файл |
|-----|------|
| Objects | [objects_lock_ocs17171_grade_cipher_stage.xml](./objects_lock_ocs17171_grade_cipher_stage.xml) |
| Listfile | [listfile_partial_load_ocs17171_grade_cipher_stage.txt](./listfile_partial_load_ocs17171_grade_cipher_stage.txt) |
| Script | [stage_repo_op_grade_cipher_20261206.sh](./stage_repo_op_grade_cipher_20261206.sh) |
| Lock log | [ocs17171_grade_cipher_stage_lock_20261206.log](./ocs17171_grade_cipher_stage_lock_20261206.log) |
| Load log | [ocs17171_grade_cipher_stage_load_20261206.log](./ocs17171_grade_cipher_stage_load_20261206.log) |
| Commit log | [ocs17171_grade_cipher_stage_commit_20261206.log](./ocs17171_grade_cipher_stage_commit_20261206.log) |

## Комментарий commit

```
OCS-17171: шифрование вилок grade minimum/average/maximum_value AES-256 в edp_incoming_reference
```

## Результат

- Lock: оба макета захвачены (exit 0)
- Partial load: exit 0, без `/UpdateDBCfg`
- Commit: оба объекта помещены (exit 0)
