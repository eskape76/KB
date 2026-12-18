# InvoiceSync — артефакты Коннектора

Описание правил и участников для загрузки в ИБ (данные справочников Коннектора).  
**Правило-приёмник в прод Бух создаёт владелец** — здесь только выгрузка/описание.

## Файлы

| Файл | Назначение |
|------|------------|
| [participants.json](./participants.json) | Две пары участников |
| [rule-kc-initiative.json](./rule-kc-initiative.json) | Правило-инициатива КЦ |
| [rule-buh-receiver.json](./rule-buh-receiver.json) | Тонкий приёмник Бух → InjectionPort |
| [package-types.json](./package-types.json) | Типы пакетов Request/Response |
| [connectorapi_seed_invoicesync_kc.bsl](./connectorapi_seed_invoicesync_kc.bsl) | Seed инициативы на VM КЦ |
| [connectorapi_seed_buh_receiver_kc.bsl](./connectorapi_seed_buh_receiver_kc.bsl) | Seed приёмника InjectionPort на VM КЦ (шаблон для выгрузки в Бух) |

## Импорт

1. Создать/проверить типы пакетов `InvoicePreparationRequest` / `InvoicePreparationResponse`.
2. Создать участников по `participants.json` (токены/URL — в ТЧ Параметры на целевой ИБ).
3. На КЦ — правило из `rule-kc-initiative.json` (транспорт initiative, ключ `Initiative`) или seed `connectorapi_seed_invoicesync_kc.bsl`.
4. Шаблон приёмника Бух — на КЦ seed `connectorapi_seed_buh_receiver_kc.bsl` (`InvoicePreparationReceiver`, источник `v82_ControlCenter`, `RelativeURL=/prepareinvoice`); выгрузить и загрузить в Бух.
5. Выгрузить обработку `InvoicePreparation` в `.epf`, загрузить двоичные данные в макет `ДвоичныеДанные`.
6. В Бух (типовая БП) есть `Товары.ИдентификаторСтроки` (ADR-021) — отдельное расширение не нужно. На Бух нужен InjectionPort (`injP_commandHandler`).
