# DEV-24 — ТЗ (CRM-12: Expected Revenue = первый счёт)

**Jira:** [DEV-24](https://drfintech.atlassian.net/browse/DEV-24)  
**Дата:** 2026-12-14 14:06:15 (Europe/Moscow)  
**Архитектор:** crew/architect  
**Модуль:** `addons/juntonia_crm` (Odoo 19)  
**Паспорт стиля Odoo:** нет.

**Пакет аналитика:** [20261214_140342_DEV-24_ANALYST-PACKAGE-crm.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-24/20261214_140342_DEV-24_ANALYST-PACKAGE-crm.md)

---

## Назначение

После **Send quotation** проставлять на opportunity **Expected Revenue** (`crm.lead.expected_revenue`) равным сумме **первого счёта** по ТЗ §5: **лицензия + депозит** (без постоплатного оборота расчётов). Восстановить прогноз воронки (kanban / pivot).

---

## Термины

| Термин | Определение |
|--------|-------------|
| Expected Revenue | Штатное поле `crm.lead`, валюта — `company_currency` записи. |
| Первый счёт (фаза 1) | Сумма строк лицензии и депозита в отправленном КП. |
| Отправленное КП | `sale.order` с `state=sent` и `juntonia_sent_locked=True` после `action_juntonia_send_quotation`. |

---

## Зависимости (обязательно)

| Задача | Требование |
|--------|------------|
| **DEV-20** (CRM-11) | **Must ship with or before DEV-24** для приёмки CRM-12. Без DEV-20 сумма КП включает платную строку расчёта — Expected Revenue будет неверным относительно §5. |
| **DEV-21** (повторные КП) | При параллельном релизе: после каждого **Send** пересчитывать revenue по **последнему** отправленному КП (см. ADR). |

---

## Функциональные требования

- **ФТ-24.1:** В `action_juntonia_send_quotation` после перевода заказа в `sent` обновить `expected_revenue` на связанной opportunity.
- **ФТ-24.2:** База суммы — **не** полный `amount_total` до DEV-20; использовать метод `_juntonia_first_invoice_amount(order)`, суммирующий **untaxed** строки с продуктами:
  - `juntonia_crm.product_template_payroll_license`
  - `juntonia_crm.product_template_security_deposit`  
  Строка `product_template_payroll_calculation` **исключается** (устойчиво и до, и после DEV-20).
- **ФТ-24.3:** Момент синхронизации — **только Send quotation** (не Create quotation).
- **ФТ-24.4:** Валюта записи: конвертировать сумму заказа (USD) в **валюту компании** opportunity на дату отправки через штатный `res.currency._convert`; записать в `expected_revenue`.
- **ФТ-24.5:** При повторном Send (сценарий DEV-21) — взять сумму из **последнего** отправленного locked КП (`sorted('id')[-1]` среди `state=sent` + `juntonia_sent_locked`).
- **ФТ-24.6:** Kanban / отчёты CRM используют обновлённое `expected_revenue` без отдельных кастомных полей.

---

## Нефункциональные требования

- **НФТ-24.1:** Правки в `crm_lead.py`; при необходимости вспомогательный метод на `sale.order` в том же модуле.
- **НФТ-24.2:** Идемпотентность: повторный вызов Send на той же opportunity без draft — не ломает revenue.
- **НФТ-24.3:** Без пересчёта исторических S00006/S00010 без решения владельца.

---

## Ограничения и допущения

- Источник — `sale.order`, не `account.move` (stub фазы 1).
- Эталон QA после DEV-20: headcount 12, rate US$2 → лицензия US$160 + депозит US$24 = **US$184** untaxed в валюте заказа; в `expected_revenue` — эквивалент в RD$ по курсу на дату Send.
- До объединённого релиза с DEV-20 приёмка DEV-24 **не** считается пройденной на старых КП.

---

## Критерии приёмки (QA)

1. **Дано** opportunity payroll, headcount 12 на **клиенте**, КП создано **после** DEV-20. **Когда** Send quotation. **Тогда** `expected_revenue` = US$184 в валюте заказа после конвертации в company currency (проверить и USD-эквивалент, и отображение RD$ на форме).
2. **Дано** отправленное КП. **Когда** kanban/pivot воронки. **Тогда** та же сумма, что на карточке opportunity.
3. **Дано** КП до DEV-20. **Тогда** сценарий вне scope приёмки DEV-24.
4. **Дано** второй Send после DEV-21. **Тогда** revenue = сумма **последнего** sent locked КП.

---

## Открытые вопросы

### К Гене

- [ ] Подтвердить: эталон приёмки **US$184** в логике заказа + отображение forecast в **RD$** на форме — ок?
- [ ] Повторные КП: **последнее отправленное** (решение архитектора по умолчанию) — подтвердить.

### К владельцу

- [ ] Единый релиз DEV-20 + DEV-24 + DEV-21?
- [ ] Скрипт backfill Expected Revenue для старых opportunity?

---

## Артефакты

- [20261214_140615_DEV-24_ARCHITECT-ARCHITECTURE-crm.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-24/20261214_140615_DEV-24_ARCHITECT-ARCHITECTURE-crm.md)
- [20261214_140615_DEV-24_ARCHITECT-ADR-expected-revenue-sync.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-24/20261214_140615_DEV-24_ARCHITECT-ADR-expected-revenue-sync.md)