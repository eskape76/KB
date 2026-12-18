# ADR-DEV-1-001: контроль смены этапа CRM (запрет drag продавца)

**Дата:** 2026-12-09  
**Статус:** принято  
**Контекст:** DEV-1 фаза 1 (S4). Продавец не должен двигать opportunity по канбану; переходы только через verbose-кнопки (позже — cron на тех же методах).

**Варианты:**

1. **Только UI** — скрыть kanban drag, readonly `stage_id` на форме.  
   - Плюсы: быстро.  
   - Минусы: API, import, server actions, Studio обходят (C6 запрещает Studio, но не RPC).

2. **Только server `write` guard** — отклонять `stage_id` без context flag.  
   - Плюсы: надёжно для API.  
   - Минусы: ломает штатные wizard lost/active если не аккуратно; kanban всё ещё визуально дёргается.

3. **UI + `write` guard + actions only** (комбинированный).  
   - Плюсы: защита в глубину; кнопки вызывают методы с `juntoya_allow_stage_change=True`.  
   - Минусы: нужно перечислить разрешённые пути (наши actions; системный won/lost — закрыть для sales).

**Решение:** вариант **3**.

**Реализация (ожидание от разработчика):**

- Override `crm.lead.write`: если `stage_id` в vals и не `self.env.context.get('juntoya_allow_stage_change')` и `type=='opportunity'` — `UserError` для пользователей без `juntoya_crm.group_juntoya_crm_closer` **или** всегда кроме явного context (предпочтение: **всегда** кроме context — даже closer не drag, только кнопки; closer использует admin lost buttons).
- Все `action_juntoya_*` меняют этап только через `with_context(juntoya_allow_stage_change=True).write({'stage_id': ...})` или внутренний `_juntoya_set_stage(code)`.
- Form/kanban: `stage_id` readonly для internal users; kanban `default_group_by` оставить, `draggable` отключить через view attrs / JS assets только если штатно нельзя — **сначала** readonly на view.
- Штатный `action_set_lost` / mark won — переопределить или убрать из view для non-closer (S12).

**Последствия:** любая новая интеграция, меняющая `stage_id`, должна использовать context или общий `_juntoya_set_stage`. Техдолг: возможны конфликты с будущими Odoo CRM automations — их отключаем/не используем в фазе 1.