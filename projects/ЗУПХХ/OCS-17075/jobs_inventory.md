# Jobs на инстансе dwh_import (выгрузка 23.09.2026)

## Боевая `ManagerSales_Bonus_2019` (enabled, daily 09:00)

| step | name | command |
|---|---|---|
| 1 | CheckActualPaymentDate | `EXEC dbo.ManagerSales_Bonus_2019_CheckActualPaymentDate` |
| 2 | SyncReferences | `EXEC dbo.ManagerSales_Bonus_2019_SyncReferences @source_server = '[1c-prod-sql-01]', @source_database = 'hhbuh_30'` |
| 3 | Sync | `EXEC dbo.ManagerSales_Bonus_2019_Sync @source_server = '[1c-prod-sql-01]', @source_database = 'hhbuh_30'` |

Schedule: `All days`, freq_type=4, active_start_time=90000.

## Песочница OCS-17075

| job | назначение |
|---|---|
| `ocs17075_probe_Reference33` | TOP 1000 договоров + currency (ручной/тестовый) |
| `ocs17075_SyncReferences` | полная копия SyncReferences → `*_OCS-17075` (создать скриптом ниже) |

Скрипт: [sql_create_job_SyncReferences_OCS17075.sql](sql_create_job_SyncReferences_OCS17075.sql)
