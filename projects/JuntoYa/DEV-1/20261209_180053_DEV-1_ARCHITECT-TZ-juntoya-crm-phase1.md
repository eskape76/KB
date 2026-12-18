# DEV-1 — модуль `juntoya_crm`, фаза 1 — ТЗ

**Jira:** [DEV-1](https://drfintech.atlassian.net/browse/DEV-1)  
**Дата:** 2026-12-09 (Europe/Moscow)  
**Роль:** architect  
**Паспорт стиля Odoo:** **NONE** — отдельного паспорта нет; ориентиры — канон DOCX 2026-11-05, [OWNER-GATE](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/20261209_175900_DEV-1_OWNER-GATE-ACCEPTED-defaults.md), [пакет аналитика](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/20261209_175903_DEV-1_ANALYST-PACKAGE-crm-phase1.md). Соглашения кода — как в существующих модулях подрядчика (`juntoya-odoo/juntoya_base`: `security` → `views` → `data`, LGPL-3, версия `19.0.x.y.z`).  
**Путь модуля:** `JuntoYa/addons/juntoya_crm` (C5).  
**Стенд:** `erp.juntoya.com` / `odoo19db`, addons-путь на ВМ отдельно от Codeando (P1–P2).

---

## Назначение

Дать продавцам JuntoYa в Odoo 19 CRM воронку продаж работодателям по канону Nov-05 (с этапом **Launch**), с профилем клиента на карточке компании, обязательными действиями вместо ручного перетаскивания по канбану, конвертацией лида по RNC, КП со снимком в строках и заглушками Sign/оплаты до полной интеграции с Accounting/Payroll.

---

## Термины

См. [пакет аналитика §Термины](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/20261209_175903_DEV-1_ANALYST-PACKAGE-crm-phase1.md). Ключевое для фазы 1:

| Термин | В Odoo |
|--------|--------|
| Лид | `crm.lead`, `type='lead'` |
| Продажа | `crm.lead`, `type='opportunity'` |
| КП | `sale.order`, связь `opportunity_id` |
| Партия загрузки | `juntoya.crm.upload.batch` (не UTM) |
| Verbose-метод | серверный метод кнопки + `message_post` в chatter |

---

## Зависимости модуля (`__manifest__.py`)

| Модуль Odoo | Зачем |
|-------------|--------|
| `crm` | лиды, этапы, воронка |
| `sale_crm` | КП из opportunity, `order_ids` |
| `sale` (тянется из `sale_crm`) | строки заказа, валюта |
| `account` | `account.payment`, ссылки на счета (stub) |
| `sign` | поле-заглушка под контракт; фаза 1 — stub-кнопка |
| `base_vat` | RNC / VAT на партнёре (P8) |
| `mail` | chatter, tracking |

**Не** зависим от `juntoya_base` / Codeando в фазе 1 (отдельный путь C5). После установки на стенд админ добавляет путь addons и `-u juntoya_crm`.

**Опционально позже:** `sale_subscription`, `documents` — не в manifest фазы 1.

---

## Границы фазы 1 (IN / stub / OUT)

### IN (обязательно)

| ID | Содержание |
|----|------------|
| S1 | Этапы Nov-05 + `requirements` на стадиях; UI labels **English** (C2) |
| S2 | Справочники и XML seeds (§Справочники) |
| S3 | Поля на `res.partner`, `crm.lead`, `sale.order` / lines |
| S4 | Кнопки переходов + verbose; **запрет** смены `stage_id` продавцом вне методов |
| S5 | Конвертация: ≥1 контакт + подтверждённый RNC → компания + opportunity Qualification |
| S6 | Дубли RNC: подсказка; одна компания на RNC; два лида на один RNC — ОК |
| S8 | КП только из продажи; снимок US$2×N, лицензия, депозит в **строках**; Send → Negotiations |
| S12 | Lost и «оплачено без платежа» — только админ + причина |
| S17 | MD воронки синхронизирован аналитиком (вне кода) |

### stub

| ID | Поведение |
|----|-----------|
| S7 | Модель партии + форма/меню; лид с источником «загрузка» → обязательная партия; **без** импорта файла и очереди разбора |
| S9 | `Mark contract signed (stub)` → Awaiting Payment + verbose |
| S10 | M2M платежи + admin `Mark first invoice paid` → **Launch** (не Won) |
| S11 | Admin `Mark first payroll invoice paid` → Won |
| C4 | Admin `Mark paid without payment` с явным verbose |

### OUT (в ТЗ для разработчика — не реализовывать)

| ID | Отложено |
|----|----------|
| S13 | Ровно одна открытая activity |
| S14 | Google Places / «два варианта адреса» |
| S15 | Cron возврата к отказавшим |
| S16 | Портал → лид самоподключения |
| — | Cron на тех же verbose-методах |
| — | Полный импорт партии, разбор по RNC |
| — | Реальный Sign workflow, автовыставление счетов, живая связка Payroll |
| — | Studio для CRM (C6) |

---

## Функциональные требования

### ФТ-воронка (S1)

- ФТ1: После установки модуля единственная рабочая цепочка opportunity-этапов: **Qualification → Negotiations → Contracting → Awaiting Payment → Launch → Won**; терминальный **Lost** (fold).
- ФТ2: У лида **нет** `stage_id` в UI воронки продаж; конвертация — кнопка **Create opportunity**.
- ФТ3: Тексты `crm.stage.requirements` на английском, отражают семантику Nov-05 (из таблицы аналитика).
- ФТ4: Штатные этапы New / Qualified / Propose **деактивировать** (`active=False`) или отвязать от pipeline team по умолчанию (P3); не удалять записи агрессивно.

### ФТ-справочники (S2)

- ФТ5: Отдельные модели для бренда, управляющей семьи, сегмента, парка/зоны, муниципалитета, услуги, источника лида, типа клиента, ключевой специальности, достоверности партии — см. [ARCHITECTURE](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/20261209_180053_DEV-1_ARCHITECT-ARCHITECTURE-juntoya-crm.md).
- ФТ6: Провинции и отрасли — **штатные** `res.country.state` (DO) и `res.partner.industry_id`; в XML **не дублировать** 32 провинции и 21 NACE.
- ФТ7: Seed услуг (3), источников (3), типов клиента (2), сегментов (2), достоверности (2), причин лида (5), причин продажи (6), парков/зон (~14+14 курортных), муниципалитетов (158 с `state_id`), товаров прайса (3, USD).
- ФТ8: UTM source/medium рекламные — **не удалять** (P4); наши источники — **не** подменой `utm.source`, а `juntoya.crm.lead.source`.

### ФТ-поля и профиль (S3)

- ФТ9: Поля лида/профиля по [карте аналитика](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/20261209_175903_DEV-1_ANALYST-PACKAGE-crm-phase1.md#карта-полей); при конвертации перенос на `res.partner` и opportunity согласно колонке «Куда при конвертации».
- ФТ10: RNC непроверенный на лиде; подтверждение → запись в `res.partner.vat` (и флаг `juntoya_rnc_confirmed`); до подтверждения конвертация блокируется.
- ФТ11: Муниципалитет выбирается с доменом по выбранной провинции партнёра.
- ФТ12: Бренд и управляющая семья — **отдельные справочники**, не `parent_id` (D1).

### ФТ-переходы и кнопки (S4)

- ФТ13: Все смены этапа opportunity — только через именованные методы (таблица кнопок ниже).
- ФТ14: Продавец не может записать `stage_id` напрямую (write/kanban/import) — см. [ADR stage-change](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/docs/adr/20261209_DEV-1_ADR-crm-stage-change-control.md).
- ФТ15: Каждый успешный переход пишет в chatter opportunity/лида минимум одну заметку по контракту verbose (§Verbose).

### ФТ-конвертация и RNC (S5–S6)

- ФТ16: **Create opportunity** при: `partner_id` (контакт), `juntoya_service_id`, `juntoya_lead_source_id`, RNC подтверждён, для источника «Upload» — `juntoya_upload_batch_id`.
- ФТ17: Если `vat` уже у другой компании — не создавать вторую; предложить привязку к существующей и создание opportunity на ней (wizard или явное сообщение + action).
- ФТ18: При вводе/подтверждении RNC — предупреждение в UI (onchange / constraint message) с ссылкой на существующую компанию/лиды.
- ФТ19: Два лида с одним RNC не блокировать.

### ФТ-КП (S8)

- ФТ20: Создание `sale.order` **только** кнопкой с opportunity (скрыть/запретить обходной путь без `opportunity_id` для ролей продавца — rights + constraint).
- ФТ21: При создании КП — три строки (или эквивалент): расчёт `headcount × US$2`, лицензия qty=1, депозит ≈ один полный расчёт; валюта логики USD (C1); депозит **не** `is_downpayment`.
- ФТ22: В `sale.order.line` поле снимка (например `juntoya_snapshot_text` или наполненный `name`) фиксирует «из чего посчитано»; после Send изменение строк отправленного КП запрещено или не пересчитывается из профиля.
- ФТ23: **Send quotation** переводит на Negotiations + verbose.

### ФТ-контракт и оплата stub (S9–S11)

- ФТ24: **Create contract** (Negotiations → Contracting) при заполненных юр. полях клиента и `juntoya_contract_company_id` (выбор админом на Contracting).
- ФТ25: Stub **Mark contract signed** → Awaiting Payment.
- ФТ26: **Mark first invoice paid** (admin) → Launch; **не** Won.
- ФТ27: **Mark first payroll invoice paid** (admin) → Won.
- ФТ28: M2M opportunity ↔ `account.payment` — см. [ADR payments](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/docs/adr/20261209_DEV-1_ADR-crm-opportunity-payment-m2m.md); в stub допускается пустой M2M + флаги admin.

### ФТ-партия (S7 stub)

- ФТ29: CRUD `juntoya.crm.upload.batch` (дата, автор, достоверность, комментарий, имя/статус).
- ФТ30: Комментарий партии копируется на лид при выборе партии (default или onchange).
- ФТ31: Импорт строк в партию — **не** в фазе 1.

### ФТ-права Lost / paid without payment (S12)

- ФТ32: Закрытие лида/продажи в Lost — только группа `juntoya_crm.group_crm_closer` (админы CRM); обязательна причина из правого списка (lead vs opportunity).
- ФТ33: Кнопки mark paid / paid without payment — та же группа (или `group_system`).
- ФТ34: Продавец при вызове API/UI получает `AccessError` / `UserError`, не только скрытую кнопку.

---

## Кнопки UI (labels EN) и verbose-контракт

Единая точка логирования: метод `_juntoya_verbose(step_code, message, **kwargs)` на `crm.lead` (подтип `mail.thread`). Формат сообщения: человекочитаемый EN (UI стенда), префикс `[JuntoYa CRM]`, код шага для будущего cron.

| Кнопка | method name | Видимость | Этап после | step_code (пример) |
|--------|-------------|-----------|------------|-------------------|
| Create opportunity | `action_juntoya_create_opportunity` | lead | Qualification | `lead_convert` |
| Create quotation | `action_juntoya_create_quotation` | Qualification | — | `quotation_create` |
| Send quotation | `action_juntoya_send_quotation` | Qualification + draft SO | Negotiations | `quotation_send` |
| Create contract | `action_juntoya_create_contract` | Negotiations | Contracting | `contract_create` |
| Mark contract signed (stub) | `action_juntoya_stub_contract_signed` | Contracting | Awaiting Payment | `contract_signed_stub` |
| Mark first invoice paid | `action_juntoya_mark_first_invoice_paid` | Awaiting Payment | Launch | `first_invoice_paid` |
| Mark first payroll invoice paid | `action_juntoya_mark_payroll_invoice_paid` | Launch | Won | `payroll_invoice_paid` |
| Mark paid without payment | `action_juntoya_mark_paid_without_payment` | Awaiting Payment / Launch | Launch / Won | `paid_without_payment` |
| Close lead (admin) | `action_juntoya_admin_close_lead` | lead | (archived) | `lead_lost` |
| Mark lost (admin) | `action_juntoya_admin_mark_lost` | opportunity not Won | Lost | `opp_lost` |

**Verbose (минимум в `message_post`):**

1. Кто выполнил (`self.env.user.display_name`).
2. Что сделано (текст кнопки / step).
3. Старый и новый этап (для opportunity), либо «Lead closed» / «Opportunity lost».
4. Для Lost — причина (`lost_reason_id` / lead reason).
5. Для paid without payment — явная фраза `Paid without registered payment (admin override)`.

Методы **идемпотентны** по этапу: повторный вызов с того же этапа — `UserError` без дублирования spam в chatter.

---

## Security

### Группы (`security/juntoya_crm_security.xml`)

| XML ID | Назначение | Наследование |
|--------|------------|----------------|
| `group_juntoya_crm_user` | продавец CRM | `sales_team.group_sale_salesman` + `crm.group_use_lead` |
| `group_juntoya_crm_closer` | админ Lost / paid stub | `base.group_system` **или** явная группа для назначения `liya@…` / CRM Manager |

Правило: `group_juntoya_crm_closer` имплицитно включает права closer; обычный user — нет.

### `ir.model.access.csv`

- Справочники: read all internal users; create/write для brand/family — all internal (ТЗ: любой сотрудник); остальные справочники — CRM manager / closer или settings.
- `juntoya.crm.upload.batch`: read sales; create/write CRM user.
- Модель связи платежей: read sales; write closer.

### Record rules

- Фаза 1: штатные правила CRM/Sales; отдельные record rules не обязательны, кроме при необходимости ограничить batch — по желанию dev (не блокер).

---

## Data XML (seeds)

| Файл | Содержание |
|------|------------|
| `data/crm_stage_data.xml` | 7 рабочих stages + Lost; `sequence`; `requirements` EN |
| `data/crm_stage_legacy_deactivate.xml` | `active=False` для штатных New/Qualified/Propose (xml id из `crm`) |
| `data/juntoya_service_data.xml` | 3 услуги |
| `data/juntoya_lead_source_data.xml` | Upload, Manual entry, Self-service (portal stub) |
| `data/juntoya_client_type_data.xml` | Employer, Payroll provider |
| `data/juntoya_segment_data.xml` | Hotels & Tourism; Free Zone & Industry |
| `data/juntoya_batch_reliability_data.xml` | Verified, Not verified |
| `data/juntoya_lost_reason_data.xml` | причины лида и продажи с `juntoya_applies_to` |
| `data/juntoya_park_zone_data.xml` | парки + курортные зоны из [ТЗ §Парк](file:///Users/eskape/Documents/Cursor/JuntoYa/Требования%20к%20CRM/Процесс%20продаж%20—%20требования%20к%20CRM.md) |
| `data/juntoya_municipality_data.xml` | 158 муниципалитетов; сверить Punta Cana / актуальность (неблокирующее) |
| `data/product_pricelist_crm_data.xml` | 3 product.template: Payroll calculation (US$2/u), License, Security deposit — USD |
| `data/ir_config_parameter.xml` | опционально: `juntoya_crm.usd_calculation_rate=2` |

**noupdate:** справочники с перечисленными значениями — `noupdate="1"` где допустимо; stages — осторожно (обновление requirements допустимо).

---

## Нефункциональные требования

- НФТ1: Совместимость Odoo **19.0** (стенд `19.0+e-20260324`).
- НФТ2: Установка/обновление модуля без Studio; только `-i`/`-u juntoya_crm`.
- НФТ3: Производительность: загрузка 158 муниципалитетов один раз при install; без N+1 в onchange RNC (один search по `vat`).
- НФТ4: Локализация UI кнопок/этапов — EN; chatter verbose — EN.
- НФТ5: Тестовый пользователь приёмки: `liya@kupchina.ca` (P7).
- НФТ6: Не ломать payroll-компании и тестовые данные Gena без нужды (P6); `parent_id`-иерархии не использовать как бренд.

---

## Ограничения и допущения

- Реальный Sign, счета и сверка банка — фаза 2; фаза 1 имитирует этапы admin-кнопками (C4).
- `base_vat` может быть не установлен на стенде — модуль declares dependency; админ ставит модуль до/вместе с CRM (P8).
- Списки парков CNZFE — seed «как в ТЗ», сверка с официальным каталогом — владелец/админ (неблокирующее).
- Полный текст муниципалитетов — в [CRM.md §Муниципалитет](file:///Users/eskape/Documents/Cursor/JuntoYa/Требования%20к%20CRM/Процесс%20продаж%20—%20требования%20к%20CRM.md); разработчик переносит в XML без сокращений.

---

## Критерии приёмки (для QA)

Перенос из [пакета аналитика §10](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/20261209_175903_DEV-1_ANALYST-PACKAGE-crm-phase1.md):

1. Pipeline: этапы Qualification → … → **Launch** → Won/Lost (EN); штатные New/Qualified/Propose не рабочие.
2. Лид → Create opportunity: одна компания с RNC, opportunity Qualification, verbose в chatter.
3. Дубликат RNC на компании: вторая компания не создаётся; предлагается существующая (S6).
4. Qualification → Create/Send quotation: строки US$2×N, лицензия, депозит; Send → Negotiations; снимок не плывёт при правке профиля.
5. Negotiations → Create contract → stub signed → Awaiting Payment, два verbose-шага.
6. Awaiting Payment → admin first paid → **Launch**, не Won.
7. Launch → admin payroll paid → Won.
8. Продавец не может Lost / paid without payment; админ может с причиной.
9. Партия создана; лид с Upload + batch; импорт файла не требуется.
10. Любая verbose-кнопка оставляет человекочитаемый лог в chatter.

**Дополнительно для архитектуры:**

11. Продавец не меняет этап drag-and-drop и через API `write({'stage_id': …})` без context bypass.
12. `utm.source` рекламные записи на месте; лиды используют `juntoya_lead_source_id`.

---

## Открытые вопросы

- [ ] Нет блокирующих к владельцу.
- [ ] Актуализация муниципалитетов / CNZFE при XML — admin при install.

---

## Связанные артефакты

- [ARCHITECTURE](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/20261209_180053_DEV-1_ARCHITECT-ARCHITECTURE-juntoya-crm.md)
- ADR: [stage-change](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/docs/adr/20261209_DEV-1_ADR-crm-stage-change-control.md), [payments](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/docs/adr/20261209_DEV-1_ADR-crm-opportunity-payment-m2m.md), [upload batch](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/docs/adr/20261209_DEV-1_ADR-crm-upload-batch-model.md), [lost reasons](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/docs/adr/20261209_DEV-1_ADR-crm-dual-lost-reasons.md)
- [FORWARD developer](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/20261209_180053_DEV-1_ARCHITECT-FORWARD-DEVELOPER-juntoya-crm-phase1.md)