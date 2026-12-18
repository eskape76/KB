# DEV-1 — CODEREVIEW REPORT — re-review `juntoya_crm`

**Дата:** 2026-12-09 18:21:00 (Europe/Moscow)  
**Роль:** codereview  
**Модуль:** `addons/juntoya_crm`  
**Повод:** повторный review после исправлений CR  
**Резолюция:** передаю QA

---

## Входные материалы

- `DEV-1/20261209_181357_DEV-1_CODEREVIEW-REPORT-juntoya-crm.md`
- `DEV-1/20261209_181357_DEV-1_CODEREVIEW-FORWARD-DEVELOPER-juntoya-crm.md`
- `DEV-1/20261209_181734_DEV-1_DEVELOPER-FORWARD-CODEREVIEW-crm-cr-fixes.md`
- `DEV-1/20261209_181734_DEV-1_DEVELOPER-SUMMARY-crm-cr-fixes.md`
- `DEV-1/20261209_180053_DEV-1_ARCHITECT-TZ-juntoya-crm-phase1.md`
- `DEV-1/20261209_180053_DEV-1_ARCHITECT-ARCHITECTURE-juntoya-crm.md`
- `addons/juntoya_crm/`

---

## Проверки

- Python AST parse для `addons/juntoya_crm/**/*.py` — OK.
- XML parse через `xml.etree.ElementTree` для `addons/juntoya_crm/**/*.xml` — OK.
- CSV parse для `addons/juntoya_crm/**/*.csv` — OK.
- VM source probe `ssh juntoya-odoo`: подтверждены Odoo 19 CRM targets:
  - `crm.crm_lead_view_form` содержит `action_set_won_rainbowman`;
  - стандартная form-кнопка `Convert to Opportunity` имеет `type="action"` и string `Convert to Opportunity`;
  - стандартный Lost wizard использует `crm.lead.lost.action_lost_reason_apply`;
  - mass conversion model `crm.lead2opportunity.partner.mass` существует.
- Install/update `-i/-u juntoya_crm` на Odoo DB не выполнялся в роли codereview.

---

## Re-review прежних finding

1. **[blocker] Стандартная CRM-конвертация** — закрыто.

   Проверено в `models/crm_lead.py` и `views/crm_lead_views.xml`:

   - form-кнопка `Convert to Opportunity` скрывается view inheritance;
   - `crm.lead.write({'type': 'opportunity'})` без JuntoYa context блокируется;
   - `crm.lead.write({'stage_id': ...})` при конвертации лида в opportunity без context блокируется;
   - `crm.lead.convert_opportunity()` блокируется без context;
   - wizard `crm.lead2opportunity.partner.action_apply()` и mass wizard `crm.lead2opportunity.partner.mass.action_apply()` блокируются.

   Разрешённый путь остаётся `action_juntoya_create_opportunity`: проверяет service/source, Upload batch, RNC confirmation, contact data, reuse/create company by normalized RNC, переводит в Qualification и пишет verbose.

2. **[blocker] Стандартный CRM Lost** — закрыто.

   Проверено в `models/crm_lead.py`, `wizards/juntoya_crm_mark_lost_wizard.py`, `views/crm_lead_views.xml`:

   - стандартная form-кнопка `Lost` скрывается;
   - `crm.lead.action_set_lost()` блокируется: non-closer получает `AccessError`, closer/system получает `UserError` с требованием JuntoYa admin action;
   - direct archive / `write({'active': False})` без `juntoya_allow_archive` блокируется;
   - стандартный wizard `crm.lead.lost.action_lost_reason_apply()` блокируется до штатной записи lost reason/feedback;
   - successful Lost остаётся через `action_juntoya_admin_close_lead` / `action_juntoya_admin_mark_lost` и custom wizard с lead/opportunity reason domain.

   Остаточная UX-заметка для QA: стандартные list/header actions CRM могут оставаться видимыми в некоторых списках, но server-side bypass закрыт. Это не blocker для передачи QA, но сценарии QA должны проверить, что такие пути не проводят запись.

3. **[major] `action_juntoya_send_quotation` без проверки Qualification** — закрыто.

   Метод теперь вызывает `_ensure_opportunity_stage('stage_qualification', ...)` перед выбором draft quotation. Поздний draft quotation не может вернуть opportunity из Contracting/Awaiting Payment/Launch назад в Negotiations.

4. **[major] ADR payments read-доступ к `account.payment`** — закрыто.

   В `security/ir.model.access.csv` добавлен read-only ACL:

   - `access_account_payment_juntoya_crm_user`
   - `account.model_account_payment`
   - `juntoya_crm.group_juntoya_crm_user`
   - read only, без write/create/unlink.

5. **[major] RNC duplicate lookup full scan** — закрыто.

   В `models/res_partner.py` добавлено stored/indexed поле `juntoya_rnc_normalized`. Duplicate compute на `crm.lead` и `_juntoya_find_or_create_company()` теперь используют targeted search по `('juntoya_rnc_normalized', '=', normalized)`, без полного скана компаний с VAT.

6. **[minor] Стандартный Won action видим в UI** — закрыто.

   Form-кнопка `action_set_won_rainbowman` скрывается. Дополнительно `action_set_won()` и `action_set_won_rainbowman()` блокируются server-side без JuntoYa context.

---

## Regression review

Новых blocker/major regressions по исправленным зонам не найдено.

Что обязательно проверить на deploy/QA, так как без registry install это нельзя считать доказанным runtime:

- view inheritance `crm.crm_lead_view_form`, `base.view_partner_form`, `sale.view_order_form`;
- install/update с dependency `base_vat`;
- реальное поведение стандартных list actions Convert/Lost/Won под пользователем `liya@kupchina.ca`;
- Launch stage после `Mark first invoice paid` и отсутствие перехода сразу в Won;
- read-only доступ sales user к payment tags / M2M без write доступа к `account.payment`.

---

## Резолюция

**передаю QA**

Созданы форварды:

- `DEV-1/20261209_182100_DEV-1_CODEREVIEW-FORWARD-ADMIN-juntoya-crm-deploy.md`
- `DEV-1/20261209_182100_DEV-1_CODEREVIEW-FORWARD-QA-juntoya-crm.md`
