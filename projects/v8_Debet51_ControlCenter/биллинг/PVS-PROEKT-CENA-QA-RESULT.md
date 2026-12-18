# PVS-PROEKT-CENA — QA-RESULT

**Дата:** 2026-10-10 00:56 (Europe/Moscow)  
**Резолюция:** готово к приёмке  
**Форвард:** [20261010_005632_PVS-PROEKT-CENA_QA-FORWARD-TEAMLEAD-cluster-price-nonzero.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261010_005632_PVS-PROEKT-CENA_QA-FORWARD-TEAMLEAD-cluster-price-nonzero.md)

| Критерий | Статус | Комментарий |
|----------|--------|-------------|
| 1 фикс-кластер | ok | mirror: цена носителя 5000, сумма 5000 |
| 2 обычный поштучный | ok | 918.75 / 1837.5 |
| 3 почасовой регресс | ok | 3000 / qty 3 |
| 4 нет подходящей строки | ok | цена 0 |
| 5 smoke InvoiceSync | ok | `price=5000` в контракте (без HTTP Acc) |

Дефектов нет. UI Client Bridge fill — остаточный риск (не Export), см. форвард.
