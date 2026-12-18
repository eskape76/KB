# ADR-DEV-1-002: связь продажа ↔ платежи (M2M) и stub «mark paid»

**Дата:** 2026-12-09  
**Статус:** принято  
**Контекст:** S10–S11, заметки Odoo §3 п.3 — признак выигрыша по `account.move.payment_state` ненадёжен; нужна хранимая связь на opportunity и admin override без платежа (C4).

**Варианты:**

1. **Только счета** (`account.move` M2O на opportunity).  
   - Плюсы: ближе к бухгалтерии.  
   - Минусы: платёж без счёта; счёт на две продажи; воронка зависит от billing.

2. **Только payment_state заказа** (`sale.order`).  
   - Плюсы: штатно.  
   - Минусы: не покрывает «деньги без КП»; Launch/Won привязаны к opportunity, не только SO.

3. **M2M `crm.lead` ↔ `account.payment`** + опциональные M2O на счета + флаги `juntoya_paid_without_payment_*`.  
   - Плюсы: источник истины на продаже; отчёты; stub и будущая автоподстановка из invoice chain.  
   - Минусы: ручное связывание в stub; relation table.

**Решение:** вариант **3**.

**Модель связи:** `juntoya.crm.lead.payment` (`lead_id`, `payment_id`, unique pair).

**Поля на opportunity:**

- `juntoya_payment_ids` M2M
- `juntoya_first_invoice_move_id`, `juntoya_payroll_invoice_move_id` — optional stub links
- `juntoya_paid_without_payment_first`, `juntoya_paid_without_payment_payroll` — Boolean, write только closer

**Переходы (фаза 1 stub):**

- `action_juntoya_mark_first_invoice_paid`: closer only; не требует заполненного M2M; verbose обязателен.
- `action_juntoya_mark_paid_without_payment`: выставляет соответствующий boolean + тот же переход этапа; verbose с маркером override.
- Фаза 2: helper `_juntoya_sync_payments_from_invoices()` для подстановки в M2M без смены этапа автоматически.

**Последствия:** нужны права read на `account.payment` для sales (read-only). Closer — link/unlink в relation.