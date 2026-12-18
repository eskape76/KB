# DEV-25 — архитектура (CRM-03)

**Jira:** [DEV-25](https://drfintech.atlassian.net/browse/DEV-25)  
**Дата:** 2026-12-14 14:06:15 (Europe/Moscow)  
**ТЗ:** [20261214_140615_DEV-25_ARCHITECT-TZ-crm.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-25/20261214_140615_DEV-25_ARCHITECT-TZ-crm.md)  
**ADR:** [20261214_140615_DEV-25_ARCHITECT-ADR-lead-service-source-validation.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-25/20261214_140615_DEV-25_ARCHITECT-ADR-lead-service-source-validation.md)

---

## Контур

```mermaid
flowchart TB
  UI[crm.lead form Source group]
  C[create / write crm.lead]
  V[_juntonia_check_lead_service_source_required]
  U[_check_juntonia_upload_batch_required]
  UI -->|required attrs type=lead| C
  C --> V
  C --> U
  V -->|skip context| X[batch/API import future]
```

---

## Метаданные

| Объект | Действие | Назначение |
|--------|----------|------------|
| `crm.lead` | extend | Метод проверки + `@api.constrains`; optional override `create` для раннего сообщения |
| `crm.lead` form view | extend | `required="type == 'lead'"` на service/source |

---

## Слои

| Компонент | Ответственность |
|-----------|-----------------|
| `_juntonia_check_lead_service_source_required()` | `if lead.type != 'lead': return`; collect missing; `ValidationError` |
| `@api.constrains('juntonia_service_id', 'juntonia_lead_source_id', 'type')` | Вызывает checker; honor context skip |
| `create` | После `super().create`, проверить leads без skip (constrains сработает на write vals — достаточно constrains) |
| `_check_juntonia_upload_batch_required` | **Не менять** семантику; оставить отдельным constrains |
| `action_juntonia_create_opportunity` | Оставить `UserError` для UX |

### Контекст skip

| Ключ | Когда |
|------|--------|
| `juntonia_skip_lead_service_source_required` | Batch upload, миграции, тесты |

Документировать в `README.md` модуля одной строкой (опционально).

---

## Контракты

| Операция | Условие | Результат |
|----------|---------|-----------|
| `create`/`write` lead | нет skip, пустые поля | `ValidationError` |
| `create`/`write` opportunity | — | без новых правил |
| Upload source | нет batch | существующий `ValidationError` |
| Create opportunity | пустые поля | `UserError` (как сейчас) |

---

## Риски и техдолг

| Риск | Влияние | Митигирование |
|------|---------|---------------|
| Legacy лиды без полей | Нельзя сохранить правки | Backfill / mass update / временный skip при миграции |
| Забытый skip в импорте | Импорт падает | Документация + пример в forward |
| Merge с DEV-23 write guard | Конфликт в `write` | Разнести по приватным методам, один `super().write` |