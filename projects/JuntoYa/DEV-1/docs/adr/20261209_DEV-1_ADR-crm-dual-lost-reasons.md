# ADR-DEV-1-004: раздельные причины закрытия лида и потери продажи

**Дата:** 2026-12-09  
**Статус:** принято  
**Контекст:** S12, ТЗ приложение — 5 причин лида и 6 причин продажи; один справочник `crm.lost.reason` в Odoo.

**Варианты:**

1. **Два справочника** (`juntoya.crm.lead.lost.reason` + использовать `crm.lost.reason` только для opp).  
   - Плюсы: полное разделение.  
   - Минусы: штатные lost wizard смотрят на `crm.lost.reason`; два UX.

2. **Один `crm.lost.reason` + поле `juntoya_applies_to`** (`lead` / `opportunity` / `both`).  
   - Плюсы: один список в настройках; домен на wizard; совместимость с CRM lost для opp.  
   - Минусы: нужен кастом wizard для lead close.

3. **Теги / разделение по категории name prefix**.  
   - Плюсы: без inherit.  
   - Минусы: хрупко для отчётов.

**Решение:** вариант **2**.

**Seed data:**

- Lead-only: No answer, Wrong contact, Company closed, Not our client, Do not contact (EN labels; RU семантика из ТЗ — в description поле при необходимости).
- Opportunity-only: Too expensive, Happy with current payroll, No staff for software, Decision postponed, Chose competitor, Signed but not paid.

**Поведение:**

- `action_juntoya_admin_close_lead` — domain `juntoya_applies_to in ('lead','both')`; пишет `juntoya_lead_lost_reason_id` или стандартное поле archive.
- `action_juntoya_admin_mark_lost` — moves to Lost stage + `lost_reason_id` с domain opportunity.
- Переопределить/скрыть штатный lost для salesperson.

**Поле лида:** `juntoya_lead_lost_reason_id` M2O `crm.lost.reason` (lead domain) — если штатный lost на lead не используется для opportunity type.

**Последствия:** отчёты фильтруют по `juntoya_applies_to`; не массово удалять 3 EN заглушки (P4) — можно деактивировать или оставить с `both`/неиспользуемыми.