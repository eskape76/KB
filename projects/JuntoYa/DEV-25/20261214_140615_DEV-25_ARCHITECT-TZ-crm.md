# DEV-25 — ТЗ (CRM-03: услуга и источник при сохранении лида)

**Jira:** [DEV-25](https://drfintech.atlassian.net/browse/DEV-25)  
**Дата:** 2026-12-14 14:06:15 (Europe/Moscow)  
**Архитектор:** crew/architect  
**Модуль:** `addons/juntonia_crm` (Odoo 19)

**Пакет аналитика:** [20261214_140342_DEV-25_ANALYST-PACKAGE-crm.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-25/20261214_140342_DEV-25_ANALYST-PACKAGE-crm.md)

---

## Назначение

Закрыть CRM-03: при **создании и сохранении** лида (`type=lead`) поля **Juntonia Service** и **Juntonia Source** обязательны; пользователь получает понятное сообщение со списком пропусков. Согласовать с уже существующей проверкой в `action_juntonia_create_opportunity` и с правилом Upload batch.

---

## Термины

| Термин | Определение |
|--------|-------------|
| `juntonia_service_id` | Услуга Juntonia на `crm.lead`. |
| `juntonia_lead_source_id` | Источник лида. |
| Upload source | Запись с `code == 'upload'`; требует `juntonia_upload_batch_id` (уже `constrains`). |

---

## Функциональные требования

- **ФТ-25.1:** Для записей с `type=lead` при `create` и `write`: если пусто `juntonia_service_id` и/или `juntonia_lead_source_id` → `ValidationError` с перечислением недостающих полей (EN, в стиле модуля).
- **ФТ-25.2:** Для `type=opportunity` — **не** применять новую обязательность (CRM-03 только лид); существующие проверки Create opportunity сохраняются.
- **ФТ-25.3:** Источник Upload: сохранить `_check_juntonia_upload_batch_required`; порядок ошибок — сначала service/source, затем batch (или одно сообщение с тремя полями — на усмотрение разработчика, QA — все три случая).
- **ФТ-25.4:** UI: `required="1"` на `juntonia_service_id` и `juntonia_lead_source_id` в группе Source **только для** `type=lead` (`required="type == 'lead'"` Odoo 17+ expr).
- **ФТ-25.5:** Контекст **`juntonia_skip_lead_service_source_required`** в `env.context` пропускает ФТ-25.1 (для будущего batch/API импорта, stub S7).
- **ФТ-25.6:** `action_juntonia_create_opportunity` — оставить явные проверки (дублирование допустимо для ясного UX на кнопке).

---

## Нефункциональные требования

- **НФТ-25.1:** Server-side валидация обязательна (`@api.constrains` + проверка в `create` после super или через единый метод `_juntonia_check_lead_service_source_required`).
- **НФТ-25.2:** Не ломать создание лидов с контекстом skip (тест: `with_context(juntonia_skip_lead_service_source_required=True)`).
- **НФТ-25.3:** Не расширять обязательность на название, RNC, контакт (вне CRM-03).

---

## Ограничения и допущения

- **Legacy-лиды** без service/source: при любом `write` сработает constrains → **заблокированы** до дозаполнения. Альтернатива «только при create» **отклонена** — противоречит «сохранении» в протоколе. Backfill — задача владельца.
- Кросс-продажа opportunity без лида (§1.2) — **вне scope** DEV-25.
- Импорт партии: создатели должны передавать `juntonia_skip_lead_service_source_required` **или** заполнять оба поля + batch для upload.

---

## Зависимости

| Задача | Связь |
|--------|--------|
| DEV-23, DEV-24 | Общий файл `crm_lead.py` — merge по методам. |
| DEV-1 ADR upload batch | Совместимость constrains upload |

---

## Критерии приёмки (QA)

1. **Дано** новый лид (New). **Когда** Save без услуги и/или источника. **Тогда** ValidationError, перечислены поля.
2. **Дано** новый лид. **Когда** заполнены service + source (и batch при Upload). **Тогда** Save успешен.
3. **Дано** legacy лид без service. **Когда** изменение другого поля. **Тогда** блокировка до заполнения service/source (или skip-контекст для admin job).
4. **Дано** заполненный лид. **Когда** Create opportunity. **Тогда** прежние проверки RNC/контакт/upload работают.
5. **Дано** `create` с `juntonia_skip_lead_service_source_required=True`. **Тогда** лид создаётся без service/source (технический сценарий).

---

## Открытые вопросы

### К Гене

- [ ] Scope: только ручной CRM UI или batch сразу с skip-контекстом?
- [ ] Required service/source на **opportunity** при каждом save — по умолчанию **нет**.

### К владельцу

- [ ] Дозаполнение legacy-лидов на стенде перед деплоем?
- [ ] Черновик лида без service/source — **нет** (строго §1.1).

---

## Артефакты

- [20261214_140615_DEV-25_ARCHITECT-ARCHITECTURE-crm.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-25/20261214_140615_DEV-25_ARCHITECT-ARCHITECTURE-crm.md)
- [20261214_140615_DEV-25_ARCHITECT-ADR-lead-service-source-validation.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-25/20261214_140615_DEV-25_ARCHITECT-ADR-lead-service-source-validation.md)