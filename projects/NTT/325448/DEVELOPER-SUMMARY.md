# 325448 — DEVELOPER-SUMMARY (OptiTrade WarehouseCode)

**Заявка:** [325448](https://taskmanager.pirgroup.ru/task.ivp/view/325448)  
**Дата:** 2026-08-28 (Europe/Moscow)  
**Роль:** developer  
**Форвард code review:** `325448/20260828_181500_325448_DEVELOPER-FORWARD-CODEREVIEW-optitrade-warehousecode.md`  
**Инструкция прода:** `325448/20260828_181500_325448_DEVELOPER-PROD-CUTOVER-optitrade-warehousecode.md`

## Изменённые файлы

1. `conf_ext_АдаптерСДГУТ/CommonModules/сдгут_ИнтеграцияОптиТрейд/Ext/Module.bsl`
   - `ТекстЗапросаДанных()`: добавлено левое соединение со `Справочник.Склады.ДополнительныеРеквизиты` по `ИдентификаторДляФормул = "СкладыОптитрейд_WarehouseCode"` для `втЗаказыПоставщикам` и `втЗаказыКлиентов` с полем `естьNull(СкладыОптитрейд_WarehouseCode.Значение, "") _WarehouseCode` (стиль запросов 1.7);
   - `Сериализовать_receipt()`: удаление ключа `WarehouseCode` из структуры `ReceiptHeader` перед `СоздатьXML`, если значение пустое / не заполнено;
   - `Сериализовать_order()`: добавлен `_WarehouseCode` в список отбора полей заголовка (`_Doc, _SelfDel, _SupNumber, _DeliveryDate, _OrderDate, _OrderNumber, _WarehouseCode`) и удаление ключа `WarehouseCode` из `OrderHeader` при пустом значении.

## Данные ИБ на VM

Скрипт настройки: `325448/connectorapi_325448_optitrade_whcode_setup.bsl`
- Дополнительный реквизит `Оптитрейд_WarehouseCode` (`СкладыОптитрейд_WarehouseCode`, строка 10) добавлен в набор свойств «Склады и магазины»;
- Склад «Склад ОптиТрейд СПБ» = `"13"`;
- Склад «Склад ОптиТрейд Томилино» = `""` (пусто).

## Самопроверка connectorapi

**Выполнена** 2026-08-28 на `v8_NTT_Trade` (`ntt_trade_vm`) после partial load `АдаптерСДГУТ` (`load_exit=0`, `upd_exit=0`).

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile ntt_trade_vm code-file 325448/connectorapi_325448_optitrade_whcode_selfcheck.bsl
```

`code: 200`, `ok: true`, 12/12 проверок успешно:

| Проверка | Результат |
|---|---|
| Запрос `втЗаказыПоставщикам` СПБ (`_WarehouseCode = '13'`) | ok |
| Запрос `втЗаказыПоставщикам` Томилино (`_WarehouseCode = ''`) | ok |
| Запрос `втЗаказыПоставщикам` Основной склад (`_WarehouseCode = ''`) | ok |
| Запрос `втЗаказыКлиентов` СПБ (`_WarehouseCode = '13'`) | ok |
| Запрос `втЗаказыКлиентов` Томилино (`_WarehouseCode = ''`) | ok |
| Запрос `втЗаказыКлиентов` Основной склад (`_WarehouseCode = ''`) | ok |
| `Receipt_Header` СПБ: `WarehouseCode = '13'` сохранен | ok |
| `Receipt_Header` Томилино: `WarehouseCode` удален | ok |
| `Order_Header` СПБ: `WarehouseCode = '13'` сохранен | ok |
| `Order_Header` Томилино: `WarehouseCode` удален | ok |
| XML СПБ: содержит `<WarehouseCode>13</WarehouseCode>` | ok |
| XML Томилино: тег `<WarehouseCode>` полностью отсутствует | ok |

E2E валидация складской системой — на QA.
