# DEV-28 — дотест contract workflow (CRM-15) — архитектура

**Jira:** [DEV-28](https://drfintech.atlassian.net/browse/DEV-28)  
**Дата:** 2026-12-14 (Europe/Moscow)

---

## Контур (текущая реализация)

```mermaid
sequenceDiagram
  participant S as Seller/Admin
  participant L as crm.lead
  participant St as stage_id
  S->>L: Create contract
  alt legal_notes empty or contract_company empty
    L-->>S: UserError
  else both set
    L->>St: Negotiations to Contracting
    L->>L: verbose contract_create
  end
  S->>L: Mark contract signed stub
  L->>St: Contracting to Awaiting Payment
```

**Участники метаданных:** `crm.lead` (`juntonia_legal_notes`, `juntonia_contract_company_id`, кнопки в `views/crm_lead_views.xml`), методы `action_juntonia_create_contract` / `action_juntonia_stub_contract_signed` в `models/crm_lead.py`. **Нет** `mail.activity` automation (S13 OUT).

---

## Метаданные

| Объект | Фаза DEV-28 (дотест) | Ветка B (после подтверждения) |
|--------|----------------------|-------------------------------|
| `crm.lead` | **read-only** анализ | Изменение валидации `action_juntonia_create_contract` |
| `views/crm_lead_views.xml` | **read-only** | `groups` / `readonly` на `juntonia_contract_company_id` по стадии/роли |
| `mail.activity` | не трогать | backlog S13 |

---

## Слои (только наблюдение)

| Слой | Сейчас |
|------|--------|
| UI | Contract Company на вкладке Contract and Payments, visible на opportunity, без разграничения seller/admin |
| Controller | Server actions на `crm.lead` |
| Security | Нет field-level ACL на `juntonia_contract_company_id` |
| Workflow | Стадия меняется только внутри `action_juntonia_*` |

---

## Варианты UX (для протокола — зафиксировать факт, не выбирать без Gena)

| ID | UX | Соответствие |
|----|-----|----------------|
| UX-1 | Block Create contract until Contract Company set (все роли) | **Текущий код** |
| UX-2 | Seller: Create without company → Contracting; admin fills company on Contracting | **ТЗ §2.3–2.4** |
| UX-3 | Contract Company read-only for seller on Negotiations; admin edits on Contracting | **ТЗ «Наша сторона»** + UX-2 |
| UX-4 | Activity to admin on transition | **ТЗ**; **не в коде** (S13 OUT) |

---

## Точки расширения (ветка B)

См. [ADR-DEV-28-001 (branch B)](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-28/docs/adr/20261214_DEV-28_ADR-crm-contract-workflow-branch-b.md) — **черновик**, не реализовывать до вердикта B.

---

## Риски

| Риск | Митигирование |
|------|---------------|
| Закрыть DEV-28 как дефект без seller test | Матрица M1–M8 обязательна |
| Менять код без ответа Gena | Только ветка B + новый developer handoff |
| Administrator ≠ Closer в проде | В протоколе указать реальную роль CRM-15 |