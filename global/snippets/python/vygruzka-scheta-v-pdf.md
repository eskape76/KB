---
title: Выгрузка PDF счёта на оплату из 1С в Загрузки
tags:
- бухгалтерия
- connectorapi
visibility: private
---

# Выгрузка PDF счёта на оплату из 1С в Загрузки

## Описание

Поиск счёта по номеру + дате + контрагенту + сумме и выгрузка печатной формы в PDF через `profaliance_invoice_pdf` (проект `v8_SelfStorage_Acc/scripts`). Поиск только по номеру находит старые счета, поэтому `find_invoice` проверяет дату, контрагента и сумму.

**Когда применять:** Нужен PDF счёта (для вложения в ПП, отправки клиенту).

**Ключевые слова:** счёт на оплату, PDF, find_invoice, export_invoice_pdf, profaliance_invoice_pdf, ekarasev, печатная форма

**Источник:** `global/docs/vygruzka-schet-pdf-downloads.md` — «Важно: контрагент при экспорте PDF»

## Код

```python
from datetime import date
from pathlib import Path
from profaliance_invoice_pdf import find_invoice, export_invoice_pdf

inv = find_invoice(
    profile="ekarasev",
    number="НКЦБ-000046",
    invoice_date=date(2026, 7, 31),
    contragent_substr="НТТ",
    amount=101370,
)
data = export_invoice_pdf(inv, profile="ekarasev", contragent_substr="НТТ")
Path.home().joinpath(
    "Downloads",
    "Счет на оплату № НКЦБ-000046 от 31.07.2026_НТТ.pdf",
).write_bytes(data)
```
