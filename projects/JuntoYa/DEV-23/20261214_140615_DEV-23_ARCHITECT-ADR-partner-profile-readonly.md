# ADR-DEV-23-001: read-only профиль клиента на opportunity

**Дата:** 2026-12-14 (Europe/Moscow)  
**Статус:** принято  
**Контекст:** CRM-09. На opportunity поля Profile Snapshot редактируемы на `crm.lead`, тогда как Create quotation и ТЗ §6 требуют канон на `res.partner`.

**Варианты:**

1. **Только UI `readonly`** на полях lead в XML.  
   - Плюсы: минимальный diff.  
   - Минусы: RPC/import пишут в копию; форма показывает **stored** на lead, а не partner — расхождение после правки клиента.

2. **Только `write` guard** (отбрасывать профильные ключи на opportunity).  
   - Плюсы: защита API.  
   - Минусы: отображение всё ещё из lead → CRM-09 не закрыт визуально.

3. **Related readonly с partner в UI + server guard** (комбинированный).  
   - Плюсы: отображение = источник истины; запись закрыта в глубину.  
   - Минусы: дубли полей в модели (`juntonia_*` на лиде + `juntonia_partner_*` related).

4. **Удалить stored профильные поля с `crm.lead` для opportunity** (миграция).  
   - Плюсы: одна правда.  
   - Минусы: ломает буфер на лиде, большой scope, миграция.

**Решение:** вариант **3**.

**Реализация (ожидание от разработчика):**

- Добавить related-поля `juntonia_partner_*` (см. архитектуру).
- В `crm_lead_views.xml` в группе Profile Snapshot: для `type=lead` — существующие поля; для `type=opportunity` — `juntonia_partner_*`, `partner_id` обязателен для показа (при пустом partner — скрыть группу или показать предупреждение).
- В `create`/`write`: при opportunity + `partner_id`, если в `vals` есть любое из `_JUNTONIA_LEAD_PROFILE_FIELD_NAMES` — `UserError('Edit client profile on the customer card.')` (текст согласовать с EN UI модуля).
- **Не** синхронизировать partner → lead при каждом read; **не** очищать legacy в этой задаче.

**Последствия:** отчёты по полям профиля на `crm.lead` для opportunity устаревают — для воронки использовать partner. Техдолг: при желании владельца — одноразовый скрипт обнуления копий на opportunity.