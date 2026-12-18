# DEV-1 — QA report — `juntoya_crm` live web

**Дата:** 2026-12-09 18:39:40 (Europe/Moscow)  
**Стенд:** https://erp.juntoya.com / `odoo19db`  
**Пользователь:** `liya@kupchina.ca` (uid 2, display `Administrator`, JuntoYa CRM User + Closer)  
**Модуль:** `juntoya_crm` `19.0.1.0.0`  
**Резолюция:** **pass with minors**

## Summary

Live web QA completed for the priority JuntoYa CRM flow. The main UI path passed:

`Lead` → Confirm RNC → Create opportunity / `Qualification` → Create quotation → Send quotation / `Negotiations` → Create contract / `Contracting` → Mark contract signed / `Awaiting Payment` → Mark first invoice paid / `Launch` → Mark first payroll invoice paid / `Won`.

Chatter verbose contract is present for every successful JuntoYa button checked, with `[JuntoYa CRM]`, human-readable English text, stage transition where applicable, and step code.

## Executed Evidence

### 1. Pipeline / stages

Verified stages through live Odoo web session:

- `Qualification` sequence 10
- `Negotiations` sequence 20
- `Contracting` sequence 30
- `Awaiting Payment` sequence 40
- `Launch` sequence 50
- `Won` sequence 60, `is_won = true`
- `Lost` sequence 70

Legacy stages are folded/renamed as `ZZZ Legacy New`, `ZZZ Legacy Qualified`, `ZZZ Legacy Propose`, `ZZZ Legacy Won`, `ZZZ Legacy Lost` with high sequences 900+.

### 2. Lead → Confirm RNC → Create opportunity

Created live web lead:

- Lead: `DEV-1 QA Web Flow 20261209-1031`
- Source: `Manual entry`
- Service: `Payroll software access`
- RNC: `101850043`
- Contact: `QA Web Contact`, `qa.web.20261209@example.com`
- Headcount: `12`
- Client type: `Employer`

Result:

- `Confirm RNC` passed.
- RNC normalized/confirmed.
- Chatter contains `[JuntoYa CRM] RNC confirmed by Administrator.` / `Step: rnc_confirm`.
- `Create opportunity` passed.
- Type changed to opportunity.
- Stage: `Qualification`.
- Company linked/created: `DEV-1 QA Web Company 20261209`.
- Chatter contains `Step: lead_convert`.

Standard `Convert to Opportunity`, `Lost`, and `Won` CRM buttons were hidden after refreshing the webclient view. JuntoYa buttons were visible.

### 3. Quotation create/send

Created quotation from opportunity UI:

- Quotation: `S00006`
- Lines:
  - `Payroll calculation: 12 employees x US$2.00`, qty `12`, unit `2`, subtotal `$24`
  - `Payroll software license: 1 named workplace`, qty `1`, unit `0`, subtotal `$0`
  - `Security deposit: one full payroll calculation (12 x US$2.00)`, qty `1`, unit `24`, subtotal `$24`
- Snapshot fields verified:
  - `Snapshot: headcount=12, rate=US$2.00 per employee.`
  - `Snapshot: one license line at quotation creation.`
  - `Snapshot: deposit equals one full payroll calculation, US$24.00.`

Result:

- `quotation_create` verbose log present.
- `Send quotation` from opportunity UI passed.
- Stage changed `Qualification` → `Negotiations`.
- Quotation `S00006` state became `sent`.
- `juntoya_sent_locked = true`.
- Attempt to edit a sent quotation line was blocked with `Sent JuntoYa quotation lines are locked.`
- `quotation_send` verbose log present.

### 4. Negotiations → Contracting → Awaiting Payment

Filled:

- Legal notes: `QA web legal notes for DEV-1 contract flow.`
- Contract company: `Profalianza Caribe SRL`

Result:

- `Create contract` passed.
- Backend stage: `Contracting`.
- Chatter contains `Step: contract_create`.
- `Mark contract signed (stub)` passed.
- Backend/UI stage: `Awaiting Payment`.
- Contract Signed Date: `2026-12-09`.
- Chatter contains `Step: contract_signed_stub`.

### 5. Awaiting Payment → Launch → Won

Result:

- `Mark first invoice paid` passed.
- Stage changed `Awaiting Payment` → `Launch`.
- Verified it did **not** go directly to `Won`.
- Chatter contains `Step: first_invoice_paid`.
- `Mark first payroll invoice paid` passed.
- Stage changed `Launch` → `Won`.
- Probability became `100`.
- Chatter contains `Step: payroll_invoice_paid`.

### 6. Lost / closer path

Created disposable opportunity for lost-path verification:

- `DEV-1 QA Lost Path 20261209`

Verified:

- `action_juntoya_admin_mark_lost` opens JuntoYa `Close as Lost` wizard.
- Applying opportunity reason `Too expensive` moved the opportunity to `Lost`.
- `lost_reason_id = Too expensive`.
- Chatter contains `[JuntoYa CRM] Opportunity lost by Administrator. Stage: Qualification -> Lost. Reason: Too expensive.` / `Step: opp_lost`.

### 7. Upload source guard

Attempted to create an Upload-source lead without batch. Result: blocked with:

`Upload batch is required for Upload lead source.`

## Minors / Limitations

- The Odoo SPA initially showed stale pre-deploy form controls until a hard webclient reload. After reload, JuntoYa form inheritance and hidden standard buttons were correct.
- Browser automation had trouble committing the Contract Company Many2one value by typing `Sunpire SRL`; selecting an available company from the dropdown and refreshing showed the value correctly. This looked like automation/focus behavior, not a module blocker.
- The disposable lost opportunity route blanked the SPA when opened directly, so the lost wizard was verified through the authenticated web session RPC rather than fully through a modal click sequence.
- Negative seller-only permission testing was not executed under a non-closer user because the provided QA user has both User and Closer groups.

## Resolution

**pass with minors**

No blockers found in the priority deployed flow. Main web UI lifecycle, custom stage transitions, quotation locking, upload batch guard, closer lost path, and verbose chatter contract passed.
