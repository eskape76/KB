# InvoiceSync — DEVELOPER-SUMMARY

**Дата:** 2026-10-10 (Europe/Moscow)  
**Роль:** developer  
**Вход (hotfix):** [20261010_011659_InvoiceSync_TEAMLEAD-FORWARD-DEVELOPER-org-filter-ui-container.md](../20261010_011659_InvoiceSync_TEAMLEAD-FORWARD-DEVELOPER-org-filter-ui-container.md)  
**Вход (возврат QA):** [20261010_014108_InvoiceSync_QA-FORWARD-DEVELOPER-org-filter-ui-container.md](../20261010_014108_InvoiceSync_QA-FORWARD-DEVELOPER-org-filter-ui-container.md)  
**Форвард CR:** [20261010_013242_InvoiceSync_DEVELOPER-FORWARD-CODEREVIEW-org-filter-ui-container.md](../20261010_013242_InvoiceSync_DEVELOPER-FORWARD-CODEREVIEW-org-filter-ui-container.md)  
**Форвард QA (повтор):** [20261010_014733_InvoiceSync_DEVELOPER-FORWARD-QA-org-filter-ui-container.md](../20261010_014733_InvoiceSync_DEVELOPER-FORWARD-QA-org-filter-ui-container.md)

## Сделано

Hotfix: фильтр организации Дебет 51 + скрытие `InvoicePreparation` в UI раздела Биллинг.

| Изменение | Где |
|-----------|-----|
| `НайтиСчетВОкнеДат(…, Организация)` + `Счет.Организация = &Организация` | `DataProcessors/InvoicePreparation/Ext/ObjectModule.bsl` |
| Чужая орг (invoiceId / найденный счёт) → code 500, строки не пишутся | тот же модуль |
| `InvoicePreparation` **в** Content `Биллинг` | `Subsystems/Биллинг.xml` |
| `UseStandardCommands=false` — убирает видимость в КИ | `DataProcessors/InvoicePreparation.xml` |
| РН `ВыполненныеРаботы` — в Content, `UseStandardCommands=true` | без дублей |
| EPF → `Template.bin` | 10255 байт |

### Доработка после QA (2026-10-10 01:47 MSK)

На диск Content уже был с `InvoicePreparation`, на ИБ КЦ — нет (после возврата объекта не перезаливали). Сделано:

- Lock `Подсистема.Биллинг` (`tcp://dt51-1c01.dt51.lan/v82_ControlCenter`)
- Partial load `Subsystems/Биллинг.xml` + `/UpdateDBCfg -server`, exit 0
- Commit в хранилище — **нет**

## Самопроверка connectorapi

**KC — выполнена повторно** (2026-10-10 01:47 Europe/Moscow):

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  CONNECTOR_BASE='http://10.211.55.4/v8_Debet51_ControlCenter/hs/connectorapi/execquery' \
  CONNECTOR_TOKEN=cursor \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py code-file \
  биллинг/connector/connectorapi_selfcheck_org_filter_kc.bsl
```

- `code: 200`, `reason: OK`
- `invoicePreparationInBilling: true`
- `registerInBilling: true`
- `useStandardCommands: false`
- `templateBytes: 10255`
- в `contentNames` есть `Обработка.InvoicePreparation`

**Acc executeBody:** не выполнялась — Acc connectorapi 404 (как у QA).

Скрипт: [connector/connectorapi_selfcheck_org_filter_kc.bsl](../connector/connectorapi_selfcheck_org_filter_kc.bsl).

## Чеклист разработчика

- [x] Запросы 1.7, `|` в многострочных литералах (без изменений в этом круге)
- [x] Partial Load + UpdateDBCfg exit 0 (подсистема Биллинг)
- [x] Self-check KC: `invoicePreparationInBilling=true`
- [x] Форвард → QA (повтор АП4; CR не нужен — кода нет)
