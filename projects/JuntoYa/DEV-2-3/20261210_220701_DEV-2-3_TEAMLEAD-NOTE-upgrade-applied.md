# DEV-2 / DEV-3 — upgrade применён на стенде

**Дата:** 2026-12-10 (Europe/Moscow)  
**От:** teamlead  
**Стенд:** `erp.juntoya.com` / `odoo19db`

---

## Что сделано

1. Код `l10n_do_hr_payroll` **19.0.1.0.16** уже лежал на ВМ; Odoo-сервис был перезапущен (ActiveEnter ~19:02 UTC).
2. RPC `button_immediate_upgrade` модуля **успешен** → `latest_version` / `installed_version` = **19.0.1.0.16**.
3. Smoke RPC (version **88**, emp **69**):
   - `holidays=0`, `legal_vacation_days=14`, `wage=30000`, `wage_with_holidays=30000`
   - смена `schedule_pay` **не** меняет `structure_type_id.default_schedule_pay`
   - версий с `holidays>0`: **0**; с `legal_vacation_days>0`: **72**
4. Веб (карточка emp 69, вкладка Payroll): видно **Wage RD$ 30,000.00 / half-month** (поле `schedule_pay`), без «Wage with Holidays».

**В Jira не писали.**

## Дальше

QA по форварду CR (полный чеклист 1–7) — по желанию владельца; критичный happy-path уже зелёный.
