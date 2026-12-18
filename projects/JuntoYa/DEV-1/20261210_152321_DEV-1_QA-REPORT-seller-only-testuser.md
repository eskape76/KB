# DEV-1 — QA report — seller-only `testuser`

**Дата:** 2026-12-10  
**Стенд:** https://erp.juntoya.com / `odoo19db`  
**Пользователь:** `testuser` (uid 47, display `TestUser`)  
**Резолюция (изначально):** **fail (blocker)** — продавец не мог пройти дальше Create quotation  
**Резолюция после фикса `19.0.1.0.2`:** **pass** — Send quotation / Create contract / stub signed работают под seller; Lost/paid по-прежнему Closer; statusbar readonly

## Подготовка пользователя

| Было | Стало |
|---|---|
| Группы: HR/Payroll/Helpdesk/… Administrators + Role/User | только **JuntoYa CRM / User** (113; implied Sales Own Docs + Show Lead Menu) |
| Компания: CONSTRUCTORA DOMCONST SRL | только **Sunpire SRL** (company switcher disabled) |
| Пароль сброшен для теста | `TestCRM2026!` |

Closer **не** выдавался. В Sales team добавлен как member (это не сняло блокер стадий).

## Результат сценария продавца

Opportunity: **DEV-1 QA Seller 20261210-1920** (`crm.lead` id **24**), КП **S00008**.

| Шаг | Результат |
|---|---|
| Create lead | pass |
| Confirm RNC | pass (`Step: rnc_confirm`) |
| Create opportunity → Qualification | pass (`Step: lead_convert`) |
| Create quotation | pass (`S00008`, `Step: quotation_create`, total 245.44) |
| Send quotation → Negotiations | **FAIL** |
| Create contract / stub signed | blocked (стадия не ушла с Qualification) |
| Closer RPC: mark paid / lost / paid without payment | pass deny — `Only JuntoYa CRM closers…` |
| Standard Lost / Won | pass deny |
| Upload source without batch | pass deny |
| UI: Closer-кнопки скрыты | pass (groups на кнопках) |
| UI: statusbar стадий readonly | pass (`can_change_stage=false`) |

## Blocker

Модуль подрядчика **`crm_stage_restrict_manager`** (`juntoya-odoo`) разрешает смену `stage_id` только группе **Sales / Administrator** (`sales_team.group_sale_manager`).

Кнопки `juntoya_crm` пишут стадию с контекстом `juntoya_allow_stage_change=True`, но restrict-модуль этот флаг **не учитывает**.

В UI под `testuser` **Send quotation** → диалог:

> Invalid Operation  
> You do not have permission to change the stage of "DEV-1 QA Seller 20261210-1920". Contact your CRM manager.

Поэтому продавец с «только CRM User» останавливается после Create quotation. Create opportunity проходит, потому что стадия фактически не меняется (уже Qualification).

## Что ок по правам Closer

- Кнопки Mark first invoice paid / payroll paid / paid without payment / Mark lost / Close lead — не видны.
- RPC на те же методы → AccessError closer.
- Компания одна: Sunpire SRL.

## Рекомендация

Согласовать один из вариантов:

1. В `crm_stage_restrict_manager.write()` пропускать смену стадии при `juntoya_allow_stage_change` (или для группы JuntoYa CRM User/Closer на кнопках).
2. Либо осознанно требовать Sales Administrator для продавца — тогда текущие JuntoYa seller-кнопки не соответствуют модели прав.

Без этого приёмка «продавец без Closer / без Sales Admin» не проходит.

## Fix applied 2026-12-10 (`juntoya_crm` 19.0.1.0.2)

- Override `_user_can_change_stage()` in `addons/juntoya_crm/models/crm_lead.py`: if context `juntoya_allow_stage_change` → allow; else `super()`.
- Manifest depends on `crm_stage_restrict_manager` (MRO order).
- Retest under `testuser`: Qualification → Negotiations → Contracting → Awaiting Payment OK.
- `can_change_stage` still False; manual write stage blocked; Closer paid/lost still AccessError.
