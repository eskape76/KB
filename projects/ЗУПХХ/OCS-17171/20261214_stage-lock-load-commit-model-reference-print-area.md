# OCS-17171 — граница печати ххModel_edp_incoming_reference (stage)

**Дата:** 14.12.2026  
**ИБ:** `hhhrm_31_karasev_stage`  
**Хранилище:** `http://repository.profaliance.ru/8.5.1.1302/conf.1ccr/hhhrm_31_karasev_stage`  
**Пользователь:** `icpm-vm-esk02@hhhrm_31_karasev_stage`  
**UpdateDBCfg:** не выполнялся

## Изменение

В макете `ОбщийМакет.ххModel_edp_incoming_reference`: `height` / `vgRows` с **116** на **129** (область печати до конца строк, включая хвост `regional_coefficient` и `office_affiliation`). Содержимое строк не менялось.

Файлы: `hrm_dev`, `conf_hhhrm_31_karasev_stage`, `hrm_dev_uz`.

## Комментарий commit

```
OCS-17171: граница печати ххModel_edp_incoming_reference height/vgRows 129
```

## Результат

- Lock: exit 0
- Partial load из `conf_hhhrm_31_karasev_stage`: exit 0
- Commit: объект помещен (exit 0)
