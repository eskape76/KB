# DEV-26 — причины закрытия лида и потери продажи (CRM-20) — ТЗ

**Jira:** [DEV-26](https://drfintech.atlassian.net/browse/DEV-26)  
**Дата:** 2026-12-14 (Europe/Moscow)  
**Роль:** architect  
**Протокол приёмки:** CRM-20, фаза 1  
**Модуль:** `addons/juntonia_crm` · Odoo 19  
**Паспорт стиля:** **NONE** (канон — ADR-DEV-1-004, seed `juntonia_lost_reason_data.xml`)

---

## Назначение

Устранить расхождение приёмки CRM-20: в wizard’ах **Close lead (admin)** и **Mark lost (admin)** пользователь Closer должен выбирать только причины из приложения ТЗ (5 + 6), без штатных причин Odoo (в т.ч. **Not enough stock**). Выбранная причина по-прежнему сохраняется через `_juntonia_apply_lost_reason` и попадает в chatter.

---

## Термины

| Термин | Определение |
|--------|-------------|
| **Причина ТЗ** | Запись `crm.lost.reason` из seed модуля с флагом `juntonia_tz_catalog=True` |
| **Штатная причина Odoo** | Запись `crm.lost.reason`, созданная модулем `crm` (без флага ТЗ) |
| **Closer** | `juntonia_crm.group_juntonia_crm_closer` |
| **`juntonia_applies_to`** | Расширение ADR-004: `lead` \| `opportunity` (значение `both` — legacy, см. ADR-DEV-26-001) |

---

## Функциональные требования

- **ФТ1:** В wizard `juntonia.crm.mark.lost.wizard` при `applies_to=lead` в Many2one **Lost reason** доступны **только** 5 lead-причин ТЗ (EN из seed).
- **ФТ2:** При `applies_to=opportunity` доступны **только** 6 opportunity-причин ТЗ.
- **ФТ3:** Штатные причины Odoo (Not enough stock и прочие) **не отображаются** и **не принимаются** сервером при confirm.
- **ФТ4:** Поведение Closer-only, verbose в chatter, archive lead vs Lost stage — **без изменений** (S12).
- **ФТ5:** После обновления модуля на существующей БД штатные активные причины, не входящие в каталог ТЗ, **деактивируются** (`active=False`), исторические ссылки на них **не переписываются** без отдельного согласования (см. открытые вопросы).
- **ФТ6:** Новые ручные записи `crm.lost.reason` в UI настроек CRM по умолчанию **не** попадают в wizard’ы Juntonia, пока явно не выставлен `juntonia_tz_catalog` (доступ Closer/settings — по текущим правам Odoo).

---

## Нефункциональные требования

- **НФТ1:** Совместимость с ADR-DEV-1-004 (один справочник + domain), без второго справочника.
- **НФТ2:** Data-файлы: seed `noupdate="1"` для 11 причин — не ломать существующие id; cleanup — отдельный data/post-init с идемпотентной деактивацией.
- **НФТ3:** Версия модуля — patch bump в `__manifest__.py` (developer).

---

## Ограничения и допущения

- Канонический перечень имён — приложение ТЗ (RU) + EN в `data/juntonia_lost_reason_data.xml`; новые причины на стенде без согласования **не** добавляем.
- Локализация RU подписей, S13 activities, отчётность CRM — **вне scope**.
- Штатный lost-wizard продавца на форме уже скрыт; другие entry points не рефакторим, кроме **обязательной** проверки в `action_confirm` wizard’а.
- Допущение: дефект воспроизводился под **Closer** через Juntonia wizard (как в пакете аналитика).

---

## Критерии приёмки

1. **Дано** opportunity, пользователь в группе Closer, **когда** открывается **Mark lost (admin)** и раскрывается список причин, **тогда** ровно 6 причин семантики ТЗ (Too expensive … Signed but not paid) и **нет** Not enough stock / иных штатных.
2. **Дано** lead, пользователь Closer, **когда** открывается **Close lead (admin)** и раскрывается список, **тогда** ровно 5 lead-причин и **нет** opportunity-only и штатных причин.
3. **Дано** выбрана допустимая причина лида, **когда** подтверждается wizard, **тогда** лид архивируется, в chatter — шаг с текстом причины, `juntonia_lead_lost_reason_id` заполнен.
4. **Дано** допустимая причина продажи, **когда** подтверждается wizard, **тогда** стадия → Lost, `lost_reason_id` заполнен, verbose в chatter.
5. **Дано** RPC/ORM попытка записать в wizard `lost_reason_id` = id штатной Odoo-причины, **когда** `action_confirm`, **тогда** `UserError` с понятным EN-текстом (как сейчас, но с проверкой каталога ТЗ).
6. **Дано** БД после `-u juntonia_crm`, **когда** открыть CRM → Configuration → Lost Reasons (или эквивалент), **тогда** Not enough stock **неактивна** (или не в домене wizard — оба слоя обязательны по архитектуре).

---

## Открытые вопросы

### К Gennady

- [ ] Подтвердить канон: только приложение ТЗ + EN seed (без новых причин на prod/TEST).
- [ ] Есть ли закрытые лиды/opp с **Not enough stock** — нужна ли миграция `lost_reason_id` для отчётов?

### К владельцу (Evgeniy)

- [ ] Стратегия истории: **деактивация без перепривязки** (решение архитектора по умолчанию) — ок?
- [ ] После фикса — ретест **только CRM-20** или регресс S12 целиком?

---

## Связанные артефакты

- [Пакет аналитика](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-26/20261214_140340_DEV-26_ANALYST-PACKAGE-crm.md)
- [ADR-DEV-1-004](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-1/docs/adr/20261209_DEV-1_ADR-crm-dual-lost-reasons.md)
- [ADR-DEV-26-001](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-26/docs/adr/20261214_DEV-26_ADR-crm-lost-reason-whitelist.md)
- [Архитектура DEV-26](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-26/20261214_140645_DEV-26_ARCHITECT-ARCHITECTURE-crm.md)