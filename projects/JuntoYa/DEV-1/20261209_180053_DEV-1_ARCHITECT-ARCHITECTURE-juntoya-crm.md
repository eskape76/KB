# DEV-1 — `juntoya_crm` — архитектура (фаза 1)

**Jira:** DEV-1  
**Дата:** 2026-12-09 (Europe/Moscow)  
**Паспорт стиля Odoo:** **NONE**  
**ТЗ:** [ARCHITECT-TZ](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/20261209_180053_DEV-1_ARCHITECT-TZ-juntoya-crm-phase1.md)

---

## Контур

```mermaid
flowchart LR
  subgraph crm_module [juntoya_crm]
    Lead[crm.lead lead]
    Opp[crm.lead opportunity]
    Batch[juntoya.crm.upload.batch]
    Dicts[juntoya.crm.* masters]
    Actions[action_* verbose methods]
  end
  Partner[res.partner company]
  SO[sale.order quotation]
  Pay[account.payment]
  Stage[crm.stage]

  Lead --> Actions
  Actions --> Opp
  Actions --> Partner
  Actions --> SO
  Actions --> Stage
  Opp --> Pay
  Lead --> Batch
  Partner --> Dicts
  Opp --> Dicts
  SO --> Opp
```

Внешние подсистемы в фазе 1: **stub** для `sign.request`, полные `account.move` (поля-ссылки опциональны). Payroll/портал — не в контуре.

---

## Модели (новые)

| Technical name | Описание | Ключевые поля |
|----------------|----------|---------------|
| `juntoya.crm.brand` | Бренд (D1) | `name`, `active` |
| `juntoya.crm.managing.family` | Управляющая семья | `name`, `active` |
| `juntoya.crm.segment` | Сегмент продаж | `name`, `code` (optional) |
| `juntoya.crm.park.zone` | Парк / курортная зона | `name`, `full_name`, `state_id` → `res.country.state`, `is_free_zone` |
| `juntoya.crm.municipality` | Муниципалитет ДР | `name`, `local_name`, `state_id` (required) |
| `juntoya.crm.service` | Услуга воронки | `name`, `sequence`, `active` |
| `juntoya.crm.lead.source` | Источник (не UTM) | `name`, `code` (`upload`, `manual`, `self_service`) |
| `juntoya.crm.client.type` | Тип клиента | `name` |
| `juntoya.crm.key.specialty` | Ключевая специальность | `name` |
| `juntoya.crm.batch.reliability` | Достоверность партии | `name` |
| `juntoya.crm.upload.batch` | Партия загрузки (S7) | `name`, `reliability_id`, `source_comment`, `state` (`draft`/`done`), `upload_date`, `create_uid` |
| `juntoya.crm.lead.payment` | M2M relation table | `lead_id`, `payment_id`, `link_type` (`manual`/`auto`) optional |

---

## Наследования (extend)

### `crm.lead`

| Поле | Тип | Lead | Opp | Примечание |
|------|-----|------|-----|------------|
| `juntoya_rnc_unverified` | Char | ✓ | — | до подтверждения |
| `juntoya_rnc_confirmed` | Boolean | ✓ | — | подтверждение продавцом |
| `juntoya_service_id` | M2O → `juntoya.crm.service` | ✓ | ✓ | обязательно |
| `juntoya_lead_source_id` | M2O → `juntoya.crm.lead.source` | ✓ | ✓ | обязательно |
| `juntoya_source_comment` | Text | ✓ | ✓ | |
| `juntoya_upload_batch_id` | M2O → batch | ✓ | ✓ | required if source=upload |
| `juntoya_pain_context` | Text | ✓ | — | |
| `juntoya_potential_monthly_revenue` | Monetary | ✓ | — | |
| `juntoya_payroll_start_month` | Date | — | ✓ | Qualification |
| `juntoya_current_payroll_provider` | Char | — | ✓ | |
| `juntoya_payroll_pain` | Text | — | ✓ | |
| `juntoya_free_months` | Integer | — | ✓ | |
| `juntoya_contract_company_id` | M2O → `res.company` | — | ✓ | админ на Contracting |
| `juntoya_client_signatory_id` | M2O → `res.partner` | — | ✓ | |
| `juntoya_payroll_payment_dates` | Text | — | ✓ | Contracting |
| `juntoya_sign_request_id` | M2O → `sign.request` | — | ✓ | stub nullable |
| `juntoya_contract_signed_date` | Date | — | ✓ | stub sets |
| `juntoya_first_invoice_move_id` | M2O → `account.move` | — | ✓ | optional stub |
| `juntoya_payroll_invoice_move_id` | M2O → `account.move` | — | ✓ | optional stub |
| `juntoya_payment_ids` | M2M → `account.payment` | — | ✓ | through `juntoya.crm.lead.payment` |
| `juntoya_paid_without_payment_first` | Boolean | — | ✓ | admin |
| `juntoya_paid_without_payment_payroll` | Boolean | — | ✓ | admin |
| `juntoya_lead_lost_reason_id` | M2O → `crm.lost.reason` | ✓ | — | domain lead-only |
| `juntoya_legal_notes` | Text | — | ✓ | юр. данные для контракта |

**Методы:** все `action_juntoya_*` из ТЗ; `_juntoya_verbose`; `write` override для `stage_id`; `active` lost для lead = archive pattern.

**Constraints:**

- `@api.constrains('juntoya_upload_batch_id', 'juntoya_lead_source_id')` — batch required for upload source.
- SQL/ORM: при конвертации проверка уникальности `vat` у `res.partner` is_company.

### `crm.lost.reason` (inherit)

| Поле | Тип |
|------|-----|
| `juntoya_applies_to` | Selection: `lead`, `opportunity`, `both` |

См. ADR dual lost reasons.

### `crm.stage` (inherit, optional)

| Поле | Тип |
|------|-----|
| `juntoya_stage_code` | Char | stable: `qualification`, `negotiations`, … для кода |

Либо только xml id в data — dev выбирает один способ; предпочтение: **xml id** + `env.ref` в Python, без лишнего поля.

### `res.partner` (inherit)

| Поле | Тип | Примечание |
|------|-----|------------|
| `juntoya_brand_id` | M2O → brand | |
| `juntoya_managing_family_ids` | M2M → family | |
| `juntoya_segment_id` | M2O → segment | |
| `juntoya_park_zone_id` | M2O → park.zone | |
| `juntoya_municipality_id` | M2O → municipality | domain `state_id` = partner state |
| `juntoya_headcount` | Integer | |
| `juntoya_turnover_pct` | Float | |
| `juntoya_key_specialty_ids` | M2M → key.specialty | |
| `juntoya_client_type_id` | M2O → client.type | |
| `juntoya_has_hourly_workers` | Boolean | квалификация |
| `juntoya_has_union` | Boolean | |
| `juntoya_profile_notes` | Text | |

`industry_id` — штатное; `state_id` — провинция; `vat` — подтверждённый RNC.

**Constraint:** unique `vat` для `is_company=True` (нормализованный RNC), с осторожностью к пустому VAT — только если заполнен.

### `sale.order` (inherit)

| Поле | Тип |
|------|-----|
| — | constraint: `opportunity_id` required if created via CRM button |
| `juntoya_sent_locked` | Boolean | set on Send |

### `sale.order.line` (inherit)

| Поле | Тип |
|------|-----|
| `juntoya_snapshot_text` | Text | снимок расчёта |

**Logic helper (server):** `_juntoya_prepare_quotation_lines(opportunity)` → creates 3 lines from partner headcount + products XML ids.

---

## Этапы CRM (`data/crm_stage_data.xml`)

| xml id (пример) | `name` (EN) | `juntoya_code`/ref | `sequence` | Fold | Is won |
|-----------------|-------------|-------------------|------------|------|--------|
| `stage_qualification` | Qualification | qualification | 10 | no | no |
| `stage_negotiations` | Negotiations | negotiations | 20 | no | no |
| `stage_contracting` | Contracting | contracting | 30 | no | no |
| `stage_awaiting_payment` | Awaiting Payment | awaiting_payment | 40 | no | no |
| `stage_launch` | Launch | launch | 50 | no | no |
| `stage_won` | Won | won | 60 | yes | yes |
| `stage_lost` | Lost | lost | 70 | yes | no |

Default CRM team: привязать stages к `crm.team` по умолчанию (`team_id` / `crm.stage` team_ids в Odoo 19 — проверить на стенде: `crm.team` member stages).

---

## Views (минимальный набор)

| XML | Назначение |
|-----|------------|
| `views/crm_lead_views.xml` | форма/лист lead+opp: поля juntoya; header buttons; скрыть lost для non-closer; readonly `stage_id` для salesperson |
| `views/res_partner_views.xml` | вкладка JuntoYa Profile |
| `views/juntoya_master_views.xml` | tree/form для справочников + batch |
| `views/sale_order_views.xml` | readonly snapshot lines после send |
| `views/juntoya_menus.xml` | Configuration → JuntoYa CRM (masters, batches) |

**Kanban:** `stage_id` readonly + `options="{'clickable': False}"` где поддерживается в 19.

---

## Wizards (опционально фаза 1)

| Модель | Назначение |
|--------|------------|
| `juntoya.crm.lead.convert.wizard` | только если штатный lead2opportunity мешает RNC — иначе кастомный `action_juntoya_create_opportunity` без wizard |

Предпочтение: **одна кнопка** без wizard, логика в методе lead (проще для QA).

| `juntoya.crm.mark.lost.wizard` | admin: выбор `lost_reason_id` с доменом по lead/opp |

---

## Слои модуля

| Слой | Ответственность |
|------|-----------------|
| `models/` | поля, constraints, actions, verbose, stage guard |
| `data/` | stages, seeds, products, deactivate legacy |
| `security/` | groups, access |
| `views/` | UI кнопок и справочников |
| `wizards/` | lost reason (если нужен) |

---

## Точки расширения (фаза 2+)

- Те же `action_juntoya_*` — вызов из `ir.cron` / automation rules.
- `juntoya.crm.upload.batch` — `line_ids` One2many + importer.
- Замена stub Sign → реальный `sign.request` state listener.
- Автозаполнение `juntoya_payment_ids` из `order_ids.invoice_ids.matched_payment_ids`.
- S13 activity enforcement.
- S14 address normalization module.

---

## Контракты

- **Verbose:** все переходы через `_juntoya_verbose(step_code, body)` → `message_post` subtype comment, `body` HTML-safe.
- **Stage change:** только с `with_context(juntoya_allow_stage_change=True)` внутри action-методов модели.
- **Lost:** `action_juntoya_admin_*` требует `lost_reason_id` в wizard или поле.

---

## Риски и техдолг

| Риск | Влияние | Митигирование |
|------|---------|---------------|
| Odoo 19 kanban всё ещё пишет `stage_id` | обход воронки | write-guard + ADR |
| `base_vat` не на стенде | install fail | dependency + инструкция admin |
| 158 municipalities XML | ошибки привязки province | data validation script optional |
| Штатный lost wizard | обход прав | override/wizard replace для closer only |
| M2M payments пустой в stub | отчёты | флаги paid_without + ADR |
| Депозит vs down payment | неверная сумма | отдельный product, code check on SO |

---

## Зависимости между ADR и кодом

| ADR | Решение кратко |
|-----|----------------|
| [stage-change](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/docs/adr/20261209_DEV-1_ADR-crm-stage-change-control.md) | write + UI readonly |
| [payments](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/docs/adr/20261209_DEV-1_ADR-crm-opportunity-payment-m2m.md) | relation model + admin stub |
| [upload batch](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/docs/adr/20261209_DEV-1_ADR-crm-upload-batch-model.md) | отдельная модель |
| [lost reasons](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/docs/adr/20261209_DEV-1_ADR-crm-dual-lost-reasons.md) | extend `crm.lost.reason` |