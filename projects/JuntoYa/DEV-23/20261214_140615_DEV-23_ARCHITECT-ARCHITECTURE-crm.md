# DEV-23 — архитектура (CRM-09)

**Jira:** [DEV-23](https://drfintech.atlassian.net/browse/DEV-23)  
**Дата:** 2026-12-14 14:06:15 (Europe/Moscow)  
**ТЗ:** [20261214_140615_DEV-23_ARCHITECT-TZ-crm.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-23/20261214_140615_DEV-23_ARCHITECT-TZ-crm.md)  
**ADR:** [20261214_140615_DEV-23_ARCHITECT-ADR-partner-profile-readonly.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-23/20261214_140615_DEV-23_ARCHITECT-ADR-partner-profile-readonly.md)

---

## Контур

```mermaid
flowchart LR
  subgraph lead_phase [type=lead]
    L[crm.lead profile fields stored editable]
  end
  subgraph convert [Create opportunity]
    C[action_juntonia_create_opportunity]
    P[res.partner company]
  end
  subgraph opp_phase [type=opportunity]
    O[crm.lead form Profile Snapshot]
    P -->|related readonly display| O
    Q[Create quotation reads partner only]
  end
  L --> C
  C --> P
  O --> Q
```

Источник истины после конвертации — **`res.partner`**. `crm.lead` хранит атрибуты **продажи** и буфер профиля **только на лиде**.

---

## Метаданные

| Объект | Действие | Назначение |
|--------|----------|------------|
| `crm.lead` | extend | Константа списка профильных полей; `create`/`write` guard; опционально related-поля `juntonia_partner_*` для отображения |
| `crm.lead` form view | extend | Два набора полей в Profile Snapshot: лид (editable) vs opportunity (related RO) |
| `res.partner` | — | Без изменений; канон профиля |

---

## Слои

| Модуль / файл | Ответственность |
|---------------|-----------------|
| `models/crm_lead.py` | `_JUNTONIA_LEAD_PROFILE_FIELD_NAMES`; `_juntonia_is_partner_profile_locked(lead)`; фильтр `vals` в `create`/`write`; related readonly поля |
| `views/crm_lead_views.xml` | `invisible` / `readonly` attrs: opportunity показывает `juntonia_partner_*`, лид — штатные поля |

### Related-поля на модели (префикс `juntonia_partner_`)

| Поле UI (opportunity) | Related |
|------------------------|---------|
| `juntonia_partner_brand_id` | `partner_id.juntonia_brand_id` |
| `juntonia_partner_managing_family_ids` | `partner_id.juntonia_managing_family_ids` |
| `juntonia_partner_segment_id` | `partner_id.juntonia_segment_id` |
| `juntonia_partner_park_zone_id` | `partner_id.juntonia_park_zone_id` |
| `juntonia_partner_municipality_id` | `partner_id.juntonia_municipality_id` |
| `juntonia_partner_headcount` | `partner_id.juntonia_headcount` |
| `juntonia_partner_turnover_pct` | `partner_id.juntonia_turnover_pct` |
| `juntonia_partner_key_specialty_ids` | `partner_id.juntonia_key_specialty_ids` |
| `juntonia_partner_client_type_id` | `partner_id.juntonia_client_type_id` |

Все — `readonly=True`, без `inverse`.

---

## Точки расширения

- Список `_JUNTONIA_LEAD_PROFILE_FIELD_NAMES` — единая точка для guard и тестов; при добавлении поля в Profile Snapshot — обновить список и related.
- Расширение RO на `industry_id` / hourly / union — добавить related с `res.partner` и строки во view.

---

## Контракты

| Событие | Поведение |
|---------|-----------|
| `create`/`write` `crm.lead` | Если `type=='opportunity'` и `partner_id`: ключи из `_JUNTONIA_LEAD_PROFILE_FIELD_NAMES` в `vals` → `UserError` |
| `action_juntonia_create_quotation` | Без изменений контракта; только `partner_id` |
| Конвертация лида | `_juntonia_company_vals` копирует профиль на **новую** компанию; локальные поля лида не удаляются |

---

## Риски и техдолг

| Риск | Влияние | Митигирование |
|------|---------|---------------|
| Старые значения профиля на `crm.lead` opportunity в БД | Путаница при отчётах по полям lead | UI только partner; guard запрещает обновление; опциональная data cleanup — отдельно |
| Дублирование имён полей в view | Ошибка наследования view | Чёткие `invisible` по `type` |
| Отчёты/Odoo Studio на полях lead | Показывают устаревшие данные | Документировать: для opportunity аналитика — partner |