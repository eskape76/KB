# ADR-DEV-28-001 (branch B): Create contract без Contract Company + права на поле

**Дата:** 2026-12-14  
**Статус:** **принято владельцем 2026-12-14** — эталон = **ТЗ §2.3–2.4** (не stub). Activity **в scope** (владелец отменил «OUT / не в первом спринте»).  
**Контекст:** DEV-28; раньше `action_juntonia_create_contract` требовал `juntonia_contract_company_id` на Negotiations — отклонение от ТЗ.

---

**Варианты (при активации branch B):**

1. **Ослабить только server action** — убрать проверку Contract Company на Create contract; оставить проверку на `action_juntonia_stub_contract_signed`.  
   - Плюсы: seller переходит на Contracting.  
   - Минусы: seller может заполнить юрлицо на Negotiations, если поле editable.

2. **Action + view ACL** — (1) + `juntonia_contract_company_id` readonly для seller до Contracting; writable для Closer/system на Contracting.  
   - Плюсы: ближе к ТЗ «админ выбирает».  
   - Минусы: нужны attrs по stage/группам; тест matrix регресс.

3. **Полный S13** — activity admin при переходе.  
   - Плюсы: полное ТЗ.  
   - Минусы: **OUT** фазы 1; отдельная задача.

**Решение владельца:** вариант **2** + полный S13 (задача админу при входе в Contracting; после выбора юрлица — задача продавцу отправить контракт).

**Изменения:**

- `action_juntonia_create_contract`: require `juntonia_legal_notes`; **не** require `juntonia_contract_company_id`.
- При переходе на Contracting: `mail.activity` → Closer (выбрать юрлицо); после записи `juntonia_contract_company_id` — закрыть activity админа, создать activity продавцу (отправить контракт).
- `action_juntonia_stub_contract_signed`: keep require Contract Company.
- View: seller `readonly` на Contract Company; Closer/system edit.

**Последствия:** CRM-15 под Administrator с пустым company больше не UserError на Create contract — ожидаемо по ТЗ; перепрогнать M1–M8.