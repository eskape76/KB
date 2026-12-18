# ADR-DEV-25-001: обязательность service/source на лиде

**Дата:** 2026-12-14 (Europe/Moscow)  
**Статус:** принято  
**Контекст:** CRM-03. Обязательность только на Create opportunity; ТЗ §1.1 требует при создании лида. Риск batch upload.

**Варианты:**

1. **Только `required` в XML.**  
   - Плюсы: быстро.  
   - Минусы: RPC/import обходят; нет единого сообщения.

2. **Только `@api.constrains`.**  
   - Плюсы: надёжно.  
   - Минусы: слабый UX до Save.

3. **XML required + `@api.constrains` + context skip** (как DEV-1 stage guard).  
   - Плюсы: UX + API + путь для batch.  
   - Минусы: legacy-лиды блокируются при edit.

4. **Валидация только на `create`, не на `write`.**  
   - Плюсы: legacy edit свободен.  
   - Минусы: противоречит протоколу «сохранении».

**Решение:** вариант **3**; legacy — **строгий constrains на write** (вариант 4 отклонён).

**Skip-контекст:** `juntonia_skip_lead_service_source_required=True` — не применять ФТ-25.1.

**Scope opportunity:** не расширять CRM-03 на `type=opportunity` без отдельной заявки.

**Последствия:** перед деплоем желателен backfill legacy-лидов. Upload batch при массовом create должен передавать skip или заполнять поля.