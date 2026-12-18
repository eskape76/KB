# DEV-2 / DEV-3 — DEVELOPER SUMMARY (payroll blockers)

**Jira:** DEV-2, DEV-3  
**Дата:** 2026-12-09 (Europe/Moscow)  
**Модуль:** `l10n_do_hr_payroll`  
**Скоуп:** только кастом, enterprise `/usr/lib` не трогали.

---

## Что сделано

| Область | Изменение |
|---------|-----------|
| `legal_vacation_days` | Новое stored-поле (default 14), UX «Vacaciones / año» |
| `holidays` | Переопределение и default 14 **удалены** из кастома |
| `create` / `write` | Принудительно `holidays = 0` в vals |
| `schedule_form_pay` | `related='schedule_pay'`, `store=True`, `readonly=True`, без `required` |
| View | Убран видимый `schedule_form_pay`; один `schedule_pay`; Vacaciones → `legal_vacation_days` |
| WORK100 | Ветки semi-monthly / bi-weekly / monthly читают `contract.schedule_pay` |
| Миграция | `migrations/19.0.1.0.16/post-migrate.py`: `holidays>0` → `legal_vacation_days`, затем `holidays=0` |
| Версия | `__manifest__.py` → **19.0.1.0.16** (на стенде в БД уже было **19.0.1.0.15**, bump по ADR `.0.1` недостаточен) |
| i18n | `es_DO.po`: строки для `legal_vacation_days` |

---

## Изменённые файлы (локальное зеркало `juntoya-odoo/l10n_do_hr_payroll/`)

1. `__manifest__.py`
2. `model/hr_contract.py`
3. `model/hr_payslip_worked_day.py`
4. `views/hr_contract_view.xml`
5. `migrations/19.0.1.0.16/post-migrate.py` (новый)
6. `i18n/es_DO.po`

---

## Деплой на VM

Путь: `/opt/odoo/custom-addons/juntoya-odoo/l10n_do_hr_payroll/` (rsync изменённых файлов).

Исправления по ходу деплоя:

- Удалены ошибочно залитые в корень модуля копии `hr_contract.py` / `hr_payslip_worked_day.py` (после первого rsync).
- После заливки от `ekarasev`: `chmod g+r` на изменённые файлы (иначе Odoo worker: `Permission denied` на XML).
- На ВМ остаётся устаревший `__pycache__/__manifest__.cpython-312.pyc` с версией **19.0.1.0.15** (root, окт 2025); `get_manifest()` с диска читает **19.0.1.0.16** — для CLI это ок.

---

## Upgrade / smoke на стенде

| Шаг | Результат |
|-----|-----------|
| `sudo -u odoo odoo -c /etc/odoo/odoo.conf -d odoo19db -u l10n_do_hr_payroll --stop-after-init` | **Не выполнен** — `sudo` запрашивает пароль (`sudo -n` отказ) |
| `systemctl restart odoo.service` | **Не выполнен** — пароль sudo |
| RPC `ir.module.module.button_immediate_upgrade` | **16 попыток — FAIL**: `Field "legal_vacation_days" does not exist` при загрузке view |

**Причина сбоя RPC (диагностика):** воркеры Odoo не перезагружали Python-модуль (`load_openerp_module`: если `odoo.addons.l10n_do_hr_payroll` уже в `sys.modules`, повторный import пропускается). Upgrade в том же процессе подхватывает **старый** `hr_contract.py` без `legal_vacation_days`, затем падает на валидации view.

**Smoke emp 69 / version 88:** не прогнан — поле `legal_vacation_days` в `odoo19db` отсутствует (`ir.model.fields` пусто).

### Самопроверка connectorapi

Не применимо (Odoo). Эквивалент — RPC smoke; **не выполнен** из-за блокера upgrade выше.

---

## Что нужно от admin / teamlead (разблокировка)

1. На ВМ (от `odoo` или через sudo):

```bash
sudo systemctl restart odoo.service
sudo -u odoo odoo -c /etc/odoo/odoo.conf -d odoo19db -u l10n_do_hr_payroll --stop-after-init
sudo systemctl restart odoo.service
```

2. Повторить smoke RPC: version **88** — `holidays==0`, `legal_vacation_days`, `wage`, `schedule_pay`; structure type **1** — `default_schedule_pay` не меняется при `write` `schedule_pay` на version.

---

## Связанные артефакты

- [ARCHITECT-FORWARD-DEVELOPER](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-2-3/20261209_182103_DEV-2-3_ARCHITECT-FORWARD-DEVELOPER-payroll-blockers.md)
- [FORWARD-CODEREVIEW](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-2-3/20261209_183241_DEV-2-3_DEVELOPER-FORWARD-CODEREVIEW-payroll-blockers.md)