# DEV-1 — DEVELOPER SUMMARY — `juntoya_crm` code review fixes

**Дата:** 2026-12-09 18:17:34 (Europe/Moscow)  
**Роль:** developer  
**Модуль:** `addons/juntoya_crm`  
**Повод:** исправления после `20261209_181357_DEV-1_CODEREVIEW-REPORT-juntoya-crm.md`

---

## Что исправлено

1. **Blocker: стандартная CRM-конвертация**
   - Скрыта штатная кнопка **Convert to Opportunity** в форме CRM.
   - Закрыты серверные обходы:
     - `crm.lead.write({'type': 'opportunity'})` без JuntoYa context;
     - `crm.lead.write({'stage_id': ...})` при конвертации лида в opportunity без JuntoYa context;
     - `crm.lead.convert_opportunity()`;
     - wizard `crm.lead2opportunity.partner`;
     - mass wizard `crm.lead2opportunity.partner.mass`.
   - Разрешённый путь остаётся `action_juntoya_create_opportunity`, который проверяет RNC, upload batch, contact data, dedupe/reuse компании, stage Qualification и пишет verbose.

2. **Blocker: стандартный CRM Lost**
   - Скрыта штатная кнопка **Lost** в форме CRM.
   - `crm.lead.action_set_lost()` теперь блокирует стандартный путь:
     - non-closer получает `AccessError`;
     - closer/system получает `UserError` с требованием использовать JuntoYa admin actions.
   - Прямой archive / `write({'active': False})` также закрыт без JuntoYa context, чтобы не было обхода Lost reason wizard.
   - Wizard `crm.lead.lost.action_lost_reason_apply()` блокируется до записи стандартного lost feedback.
   - Разрешённые пути остаются `action_juntoya_admin_close_lead` и `action_juntoya_admin_mark_lost` с JuntoYa wizard, closer group, lead/opportunity reason domains и verbose.

3. **Major: Send quotation stage transition**
   - `action_juntoya_send_quotation` теперь разрешён только из Qualification через `_ensure_opportunity_stage('stage_qualification', ...)`.
   - Повторный/поздний draft quotation больше не может вернуть opportunity из Contracting/Awaiting Payment/Launch назад в Negotiations.

4. **Major: ADR payments ACL**
   - Добавлен read-only ACL на `account.payment` для `juntoya_crm.group_juntoya_crm_user`.
   - Sales user может читать M2M payments без write/create/unlink прав.

5. **Major: RNC duplicate lookup**
   - На `res.partner` добавлено stored/indexed поле `juntoya_rnc_normalized`.
   - Duplicate compute на лиде и `_juntoya_find_or_create_company()` больше не сканируют все компании с VAT; lookup идёт targeted domain по `juntoya_rnc_normalized`.
   - Уникальность RNC компании также проверяется targeted lookup по indexed normalized field.

6. **Minor: стандартный Won action**
   - Скрыта штатная кнопка **Won**.
   - `action_set_won()` и `action_set_won_rainbowman()` дополнительно блокируются серверно без JuntoYa context.
   - Разрешённый путь к Won остаётся `action_juntoya_mark_payroll_invoice_paid`.

---

## Изменённые файлы

- `addons/juntoya_crm/models/crm_lead.py`
- `addons/juntoya_crm/models/res_partner.py`
- `addons/juntoya_crm/views/crm_lead_views.xml`
- `addons/juntoya_crm/security/ir.model.access.csv`

Код в `juntoya-odoo/` не менялся.

---

## Проверки

- `python3 -m compileall -q addons/juntoya_crm` — OK.
- XML parse check для `addons/juntoya_crm/**/*.xml` — OK.
- IDE lints для изменённых файлов — OK.

Не выполнялось: `-i/-u juntoya_crm` на Odoo 19 dev DB, так как исправления внесены только в рабочий путь `addons/juntoya_crm` и не деплоились на VM.
