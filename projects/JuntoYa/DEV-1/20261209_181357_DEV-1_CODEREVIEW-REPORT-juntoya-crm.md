# DEV-1 — CODEREVIEW REPORT — `juntoya_crm`

**Дата:** 2026-12-09 18:13:57 (Europe/Moscow)  
**Роль:** codereview  
**Модуль:** `addons/juntoya_crm`  
**Odoo:** 19.0 target, стиль Odoo: NONE  
**Резолюция:** возврат разработчику

---

## Входные материалы

- `knowledgebase/team/crew/codereview/PROMPT.md`
- `knowledgebase/team/crew/codereview/CHECKLIST.md`
- `DEV-1/20261209_180839_DEV-1_DEVELOPER-FORWARD-CODEREVIEW-juntoya-crm.md`
- `DEV-1/20261209_180839_DEV-1_DEVELOPER-SUMMARY-juntoya-crm.md`
- `DEV-1/20261209_180053_DEV-1_ARCHITECT-TZ-juntoya-crm-phase1.md`
- `DEV-1/20261209_180053_DEV-1_ARCHITECT-ARCHITECTURE-juntoya-crm.md`
- `DEV-1/docs/adr/*.md`
- `addons/juntoya_crm/`

---

## Проверки

- `python3 -m compileall -q addons/juntoya_crm` — OK.
- XML well-formedness через `xml.etree.ElementTree` — OK.
- Локальный import `odoo` — недоступен.
- VM read-only probe: `/usr/bin/odoo`, версия `19.0+e-20260324`, config `/etc/odoo/odoo.conf`.
- VM source check: `crm.stage.is_won`, `crm.stage.requirements`, `crm.crm_lead_view_form`, legacy `crm.stage_lead1/2/3` есть в установленном source-пакете.
- `odoo shell -d odoo19db` под SSH-пользователем не открыл registry из-за PostgreSQL peer-auth; install/update модуля на DB не выполнялся.

---

## Соответствие ТЗ и архитектуре

Часть каркаса реализована: manifest, основные модели, seed-data, stage chain с Launch, кастомные verbose-кнопки, RNC-поля, quotation snapshot lines, upload batch, dual lost reasons, payment link model.

Критичные контракты ТЗ/ADR пока не закрыты:

- штатная CRM-конвертация лида остаётся доступной рядом с `action_juntoya_create_opportunity`;
- штатный CRM Lost остаётся доступным и серверно не переопределён;
- кастомный `Send quotation` может переводить opportunity в Negotiations не только из Qualification;
- права на `account.payment` не соответствуют ADR payments.

---

## Замечания

1. [blocker] `addons/juntoya_crm/views/crm_lead_views.xml`, `addons/juntoya_crm/models/crm_lead.py` — штатная кнопка/действие **Convert to Opportunity** не скрыто и серверно не закрыто.

   В Odoo 19 базовая форма `crm.crm_lead_view_form` содержит стандартное action `crm.action_crm_lead2opportunity_partner`. Модуль добавляет рядом свою кнопку `action_juntoya_create_opportunity`, но не убирает штатный путь и не переопределяет стандартный wizard/convert flow.

   Риск: продавец может конвертировать лид без подтверждённого RNC, без обязательной партии для Upload, без reuse компании по RNC, без stage Qualification по контракту модуля и без verbose `[JuntoYa CRM]`. Это нарушает ФТ13-18 и acceptance scenarios 2-3.

   Рекомендация: скрыть/заменить стандартный convert action в views для JuntoYa CRM и добавить серверную защиту стандартного conversion path. Отдельно закрыть API-вариант `write({'type': 'opportunity', 'stage_id': ...})` для лида, потому что текущий `write` guard фильтрует `type == 'opportunity'` до применения `vals`.

2. [blocker] `addons/juntoya_crm/views/crm_lead_views.xml`, `addons/juntoya_crm/models/crm_lead.py` — штатный CRM Lost не закрыт серверно.

   VM source Odoo 19: стандартный `crm.lead.action_set_lost()` делает `action_archive()` и затем пишет `lost_reason_id`/`probability`, не меняя `stage_id`. Поэтому текущий stage guard не срабатывает. Стандартные UI actions `crm.crm_lead_lost_action` присутствуют в CRM views.

   Риск: продавец может закрыть lead/opportunity как Lost через штатный wizard/action без группы `juntoya_crm.group_juntoya_crm_closer`, без JuntoYa Lost stage, без разделения lead/opportunity reasons и без verbose-контракта. Это прямое нарушение S12, ФТ32-34, ADR dual lost reasons и acceptance scenario 8.

   Рекомендация: переопределить стандартные lost entry points (`action_set_lost` и/или wizard `crm.lead.lost.action_lost_reason_apply`) для JuntoYa records либо полностью скрыть стандартные actions и оставить серверный запрет с `AccessError` для non-closer. Все successful Lost должны идти через `action_juntoya_admin_close_lead` / `action_juntoya_admin_mark_lost`.

3. [major] `addons/juntoya_crm/models/crm_lead.py` — `action_juntoya_send_quotation` не проверяет исходный этап Qualification.

   Метод разрешает отправку любого draft quotation на любой opportunity и затем с context bypass переводит stage в Negotiations. Это может откатить opportunity из Contracting/Awaiting Payment/Launch назад в Negotiations, если остался draft order.

   Рекомендация: добавить stage precondition как у `action_juntoya_create_quotation`: Send quotation допустим только из Qualification и только для ожидаемого draft quotation.

4. [major] `addons/juntoya_crm/security/ir.model.access.csv`, `addons/juntoya_crm/models/crm_lead.py` — не выполнен ADR payments по read-доступу к `account.payment` для sales.

   Модуль даёт sales read на `juntoya.crm.lead.payment`, но не даёт read на comodel `account.payment`. На Odoo 19 стандартный ACL `account.payment` доступен accounting groups (`account.group_account_readonly` / `account.group_account_invoice`), не обычным CRM sales users.

   Риск: sales user с `juntoya_crm.group_juntoya_crm_user` может получить access error при отображении/чтении `juntoya_payment_ids` или связанных payment links. ADR-DEV-1-002 прямо требует read на `account.payment` для sales.

   Рекомендация: согласованно добавить read-only ACL для `account.payment` на `juntoya_crm.group_juntoya_crm_user` или изменить UI/model contract так, чтобы sales не читали платежи напрямую. Второй вариант потребует подтверждения архитектора, потому что расходится с ADR.

5. [major] `addons/juntoya_crm/models/crm_lead.py` — RNC duplicate compute делает полный поиск всех компаний с VAT на каждую запись.

   `_compute_juntoya_duplicate_partner_id` вызывает `partners.search([('is_company', '=', True), ('vat', '!=', False)])` и затем сравнивает нормализованный VAT в Python. Это не один targeted search по RNC и будет деградировать на базе с большим числом компаний; в списке лидов non-stored compute может стать N+1/O(N*M).

   Рекомендация: хранить/искать нормализованный RNC через отдельное индексируемое поле или хотя бы ограничить поиск доменом по нормализованному/каноническому значению. Если нужны подсказки по лидам с тем же RNC, добавить отдельную targeted-проверку, не блокируя два лида с одним RNC.

6. [minor] `addons/juntoya_crm/views/crm_lead_views.xml` — стандартная кнопка **Won** остаётся в UI.

   Серверный `stage_id` guard должен заблокировать стандартный `action_set_won_rainbowman`, но пользователь увидит штатный путь, который будет падать `UserError`. Это не даёт обхода Won, но ухудшает UX и может путать QA.

   Рекомендация: скрыть стандартный Won action для JuntoYa CRM и оставить только `Mark first payroll invoice paid`.

---

## Чеклист

- Общий чеклист code review: 10/14 применимых пунктов OK.
- Odoo/TZ checklist DEV-1: не пройден из-за blockers по стандартной конвертации и стандартному Lost.
- BSL/EXTCODE/1C style passport: не применимо, модуль Odoo 19, стиль Odoo: NONE.

---

## Возврат разработчику

Обязательные исправления перед повторным codereview:

1. Закрыть штатную конвертацию CRM и API/direct-write обход, чтобы conversion выполнялся только через `action_juntoya_create_opportunity` с RNC/batch/dedupe/verbose.
2. Закрыть штатный CRM Lost на UI и server side; non-closer должен получать `AccessError`/`UserError`, successful Lost — только через JuntoYa admin actions.
3. Ограничить `action_juntoya_send_quotation` этапом Qualification.
4. Выполнить ADR payments по read-доступу к `account.payment` либо получить архитектурное решение на иной контракт.
5. Исправить RNC duplicate lookup без полного скана компаний.
6. Скрыть стандартный Won action или явно задокументировать и согласовать остаточный UX, если он остаётся заблокированным серверно.

После исправлений повторить:

- `python3 -m compileall -q addons/juntoya_crm`
- XML parse check
- install/update на Odoo 19 dev DB: `-i/-u juntoya_crm`
- ручные проверки QA scenarios 1-10, особенно стандартные CRM buttons/actions и direct API write.

---

## Резолюция

**возврат разработчику**

Admin deploy и QA forward не создаются: модуль пока не проходит code review gate.
