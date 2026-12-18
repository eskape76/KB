# DEV-1 — DEVELOPER SUMMARY — juntoya_crm

**Дата:** 2026-12-09 (Europe/Moscow)  
**Роль:** developer  
**Модуль:** `addons/juntoya_crm`  
**Версия:** `19.0.1.0.0`  
**Стиль Odoo:** NONE

## Что реализовано

- Создан standalone addon `addons/juntoya_crm`; код не размещался в `juntoya-odoo/`, Studio не использовалась.
- Добавлен manifest с зависимостями `crm`, `sale_crm`, `account`, `sign`, `base_vat`, `mail`.
- Реализованы master-модели: brand, managing family, segment, park/zone, municipality, service, lead source, client type, key specialty, batch reliability.
- Реализованы `juntoya.crm.upload.batch` и `juntoya.crm.lead.payment`.
- Расширены `crm.lead`, `res.partner`, `crm.lost.reason`, `sale.order`, `sale.order.line`.
- Добавлены стадии Nov-05: Qualification, Negotiations, Contracting, Awaiting Payment, Launch, Won, Lost; штатные New/Qualified/Propose деактивируются XML-данными.
- Добавлены XML seed-данные: услуги, источники, типы клиента, сегменты, достоверность партии, lost reasons, 29 park/resort-zone records, 158 municipalities из TZ appendix, 3 products и USD pricelist.
- Реализованы verbose-кнопки `action_juntoya_*` на `crm.lead`, включая conversion, quotation, send, contract, stub signed, first paid, payroll paid, paid without payment, lead close, opportunity lost.
- Добавлен server-side guard на прямую запись `stage_id` для opportunity: этап меняется только с context `juntoya_allow_stage_change` из module actions.
- Реализован RNC confirm flow: unverified RNC, confirmation flag, duplicate company hint, conversion reuses existing company instead of creating a duplicate.
- Реализовано создание quotation только из opportunity: 3 snapshot lines (`US$2 x headcount`, license, deposit), sent lock for lines, Send quotation -> Negotiations.
- Реализованы admin-only lost wizard и admin-only paid stubs.
- Добавлены CRM/partner/sale/master/batch views и меню JuntoYa CRM.
- Добавлен `addons/juntoya_crm/README.md` с install/deploy notes.

## Checklist status

- [x] Module skeleton `19.0.1.0.0`, manifest dependencies.
- [x] Models masters + upload batch + lead payment link.
- [x] Extensions for `crm.lead`, `res.partner`, `crm.lost.reason`, `sale.order`, `sale.order.line`.
- [x] Data: Nov-05 stages with Launch, legacy stage deactivation, seeds, 3 quotation products, USD pricelist.
- [x] Views: EN buttons, fields, partner tab, batch menu, readonly stage in form.
- [x] Security: `group_juntoya_crm_user`, `group_juntoya_crm_closer`, access CSV.
- [x] `action_juntoya_*`, `_juntoya_verbose`, stage write guard.
- [x] RNC confirm/dedupe and conversion without second company.
- [x] Quotation from opportunity with 3-line snapshot and sent line lock.
- [x] Stub contract signed/payment advances and admin paid-without-payment.
- [x] Admin-only lost wizard with lead/opportunity reason domains.
- [x] README install notes.

## Validation performed

- `python3 -m compileall addons/juntoya_crm` — OK.
- XML well-formedness via Python stdlib `xml.etree.ElementTree` — OK.
- Cursor lints on `addons/juntoya_crm` — no diagnostics.
- Seed coverage check: 158 municipalities, 29 parks/resort zones.

## Known install-time risks for code review/admin

- Odoo runtime was not available locally, so `-i juntoya_crm` was not executed in this session.
- Review should verify Odoo 19 exact view inheritance points, especially CRM form and sale order line XPath.
- Review should verify external IDs for legacy CRM stages (`crm.stage_lead1`, `crm.stage_lead2`, `crm.stage_lead3`) on the target Odoo 19 database.
- Product license price is seeded as `0.00` USD because phase 1 TZ specifies the license line but not the canonical price. README calls this out for target-db adjustment if needed before QA.

## Deploy notes for next role

Do not deploy automatically from developer role. Admin/code-review should copy/sync `addons/juntoya_crm` to the VM custom addons path, ensure the addons path includes the local `addons` directory, restart Odoo, update apps, then install/update `juntoya_crm` on the dev database.
