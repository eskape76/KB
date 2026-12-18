# DEV-24 — архитектура (CRM-12)

**Jira:** [DEV-24](https://drfintech.atlassian.net/browse/DEV-24)  
**Дата:** 2026-12-14 14:06:15 (Europe/Moscow)  
**ТЗ:** [20261214_140615_DEV-24_ARCHITECT-TZ-crm.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-24/20261214_140615_DEV-24_ARCHITECT-TZ-crm.md)  
**ADR:** [20261214_140615_DEV-24_ARCHITECT-ADR-expected-revenue-sync.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-24/20261214_140615_DEV-24_ARCHITECT-ADR-expected-revenue-sync.md)

---

## Контур

```mermaid
sequenceDiagram
  participant U as User
  participant L as crm.lead
  participant A as action_juntonia_send_quotation
  participant SO as sale.order
  participant C as res.currency

  U->>A: Send quotation
  A->>SO: state=sent, juntonia_sent_locked
  A->>SO: _juntonia_first_invoice_amount()
  SO-->>A: USD untaxed license+deposit
  A->>C: _convert to company_currency
  A->>L: write expected_revenue
  A->>L: stage Negotiations (как сейчас)
```

---

## Метаданные

| Объект | Действие | Назначение |
|--------|----------|------------|
| `crm.lead` | extend | `_juntonia_first_invoice_amount(order)`; `_juntonia_sync_expected_revenue_from_order(order)`; вызов из `action_juntonia_send_quotation` |
| `sale.order` | — | Без новых stored полей; чтение `order_line` |

---

## Слои

| Метод | Ответственность |
|-------|-----------------|
| `_juntonia_first_invoice_amount(self, order)` | Sum `price_subtotal` строк, чей `product_id.product_tmpl_id` ∈ {license, deposit} xmlids |
| `_juntonia_sync_expected_revenue_from_order(self, order)` | Конвертация в `self.company_currency`; `write({'expected_revenue': amount})` с `juntonia_allow_stage_change` при необходимости только для revenue (stage отдельно) |
| `action_juntonia_send_quotation` | После lock order → sync revenue |

### Идентификация строк

```text
license_xmlid  = juntonia_crm.product_template_payroll_license
deposit_xmlid  = juntonia_crm.product_template_security_deposit
calc_xmlid     = juntonia_crm.product_template_payroll_calculation  # exclude
```

Использовать `env.ref(..., raise_if_not_found=False)` и сравнение `product_tmpl_id.id`.

---

## Точки расширения

- После полного DEV-20 можно **опционально** упростить до `order.amount_untaxed`, если гарантировано отсутствие платной строки расчёта — **не** делать в DEV-24 без ADR-2.
- DEV-21: при Send с Negotiations вызывать тот же `_juntonia_sync_expected_revenue_from_order`.

---

## Контракты

| Триггер | Поле | Значение |
|---------|------|----------|
| `action_juntonia_send_quotation` | `expected_revenue` | license+deposit untaxed, в company currency |
| Create quotation | — | **Не** трогать |
| Изменение строк sent locked order | — | **Не** пересчитывать автоматически (lock уже есть) |

---

## Риски и техдолг

| Риск | Влияние | Митигирование |
|------|---------|---------------|
| Курс RD$/USD на дату Send | Расхождение с US$184 в отчёте | QA проверяет оба: сумма строк заказа USD + converted revenue |
| DEV-20 не в релизе | Неверная приёмка | Gate в ТЗ + CI checklist |
| Несколько sent КП | Неверный forecast | Last sent wins (ADR) |