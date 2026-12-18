# ADR-DEV-27-001: UI-фильтр Municipality при заполненном State

**Дата:** 2026-12-14  
**Статус:** принято  
**Контекст:** CRM-23; после DEV-1 hotfix убран `domain="[('state_id', '=', state_id)]"` из view (пустой State → `state_id=False` → пустой каталог). Onchange domain в Odoo 19 web **не** применяется к Many2one dropdown (см. hotfix note).

---

**Варианты:**

1. **Вернуть static view domain** ` [('state_id', '=', state_id)]`.  
   - Плюсы: привычно для Odoo.  
   - Минусы: **регрессия DEV-1** при пустом State; hotfix откатывается.

2. **Два поля municipality** (visible/invisible по `state_id`) с разными domain.  
   - Плюсы: без Python search.  
   - Минусы: дублирование поля, хрупкий XML.

3. **View domain expression** `state_id and [('state_id', '=', state_id)] or []` (если парсер Odoo 19 на стенде поддерживает).  
   - Плюсы: один field.  
   - Минусы: непроверенная переносимость между патчами Odoo; риск silent fail → оставить как **опциональный shortcut** только после проверки developer.

4. **Context на поле + override `_name_search` на `juntonia.crm.municipality`**.  
   - Плюсы: пустой `state_id` → context `False` → полный каталог; заполненный → фильтр; не зависит от onchange.  
   - Минусы: фильтр привязан к формам, передающим context (наш scope).

**Решение:** вариант **4** (primary). Developer **может** дополнительно проверить вариант 3 на `erp.juntoya.com`; при подтверждении — можно упростить, но **constraint + write-clear** остаются обязательными.

**Последствия:**

- Серверный constraint обязателен (UI не защищает API).
- Константу context `'juntonia_municipality_state_id'` документировать в коде модели municipality.
- Не менять seed 158 записей.