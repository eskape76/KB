# DEV-1 — admin deploy notes (executed by orchestrator)

**Дата:** 2026-12-09  
**Стенд:** erp.juntoya.com / odoo19db

## Done

- Module synced to `/opt/odoo/custom-addons/juntoya_crm` (parent `/opt/odoo/custom-addons` already in `addons_path`; no conf edit / no Codeando tree).
- `base_vat` installed.
- `juntoya_crm` installed `19.0.1.0.0`.
- Odoo 19 fixes applied during install: `res.groups.privilege`, no `crm.stage.active`, xpath without `@string`.
- Legacy stages folded/renamed (incl. legacy Won/Lost).
- User `liya@kupchina.ca` (uid 2) in JuntoYa CRM User + Closer.
- API smoke: Confirm RNC + Create opportunity → Qualification (with valid DO VAT); verbose chatter present.

## Note for QA

- DO RNC must pass `base_vat` (format like `101850043` / `1-01-85004-3`). Fake 9-digit numbers fail.
- License product seed price is `0.00` USD placeholder.
