# DEV-1 — HOTFIX: municipality domain + license US$160/year

**Дата:** 2026-12-09 · **Стенд:** erp.juntoya.com / `odoo19db` · **Версия модуля в манифесте:** `19.0.1.0.1`

## Что изменено

- Municipality: убран статический `domain="[('state_id', '=', state_id)]"` из `views/crm_lead_views.xml` и `views/res_partner_views.xml` (при пустом State домен превращался в `state_id = False` → каталог пуст).
- `models/crm_lead.py`, `models/res_partner.py` — `_onchange_juntoya_state_id`: State задан → домен `[('state_id', '=', state.id)]`, пусто → `[]`; очистка несовпадающего Municipality сохранена.
- `data/product_pricelist_crm_data.xml` — `product_template_payroll_license.list_price` `0.0` → `160.0` (US$160/год, owner decision).
- `README.md` — упоминание placeholder 0.00 заменено на US$160/year.
- `__manifest__.py` — `19.0.1.0.0` → `19.0.1.0.1`.
- Seed муниципалитетов не менялся.

## Деплой

- Pre-check на VM: 158 муниципалитетов, San Felipe (id 102, Puerto Plata (DO)) есть — seed ок.
- `rsync` `addons/juntoya_crm/` → `/opt/odoo/custom-addons/juntoya_crm/` (7 файлов).
- Upgrade через XML-RPC `button_immediate_upgrade` (admin): OK, вьюхи обновлены.
- Файл `noupdate="1"` → цена live-продукта выставлена вручную: `product.template` JY-PAY-LIC (id 7) `list_price = 160.0`.

## Ограничение (нужен sudo)

У `ekarasev` нет passwordless sudo → `systemctl restart odoo` / CLI `-u` недоступны. Следствия до ближайшего рестарта Odoo:

- Python-часть (onchange) работает на старом коде в памяти воркеров. Некритично: основной фикс — в view (domain убран), а web-клиент Odoo 19 не использует домен из onchange.
- `ir.module.module.latest_version/installed_version` всё ещё показывают `19.0.1.0.0` (манифест закэширован процессом). Выровняется после `sudo systemctl restart odoo.service` (опц.: `sudo -u odoo odoo -c /etc/odoo/odoo.conf -d odoo19db -u juntoya_crm --stop-after-init`).

## Верификация (RPC)

| Проверка | Результат |
|---|---|
| `juntoya.crm.municipality` count (active_test=False) | 158 |
| San Felipe | да, id 102, `Puerto Plata (DO)` |
| `name_search('San Felipe')` без state | `[[102, 'San Felipe']]` |
| view crm.lead / res.partner: поле `juntoya_municipality_id` | без `domain` |
| `JY-PAY-LIC` `list_price` | 160.0 (было 0.0) |

UI-ретест (Lead без State → Municipality `San Felipe`): **PASS** после hard reload вебклиента (⌘⇧R). Первый прогон без reload дал stale Create-only — кэш SPA.

Клиенту: на стенде показывать после hard reload; лицензия JY-PAY-LIC = **US$160**; sudo restart Odoo желателен для выравнивания `19.0.1.0.1` / onchange в воркерах (не блокер UX).
