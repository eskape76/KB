# DEV-26 — причины lost (CRM-20) — архитектура

**Jira:** [DEV-26](https://drfintech.atlassian.net/browse/DEV-26)  
**Дата:** 2026-12-14 (Europe/Moscow)

---

## Контур

```mermaid
flowchart LR
  subgraph UI
    B1[Close lead admin]
    B2[Mark lost admin]
    W[juntonia.crm.mark.lost.wizard]
  end
  subgraph Data
    LR[(crm.lost.reason)]
    Seed[juntonia_lost_reason_data.xml]
    Clean[juntonia_lost_reason_cleanup]
  end
  B1 --> W
  B2 --> W
  W -->|domain + confirm| LR
  Seed --> LR
  Clean --> LR
```

Корневая причина дефекта: domain wizard’а допускает `juntonia_applies_to in (applies_to, **both**)`; у штатных записей Odoo после inherit default поля = **`both`** → они проходят фильтр. Seed Juntonia задаёт только `lead` / `opportunity`.

---

## Метаданные

| Объект | Действие | Назначение |
|--------|----------|------------|
| `crm.lost.reason` | extend | Boolean `juntonia_tz_catalog` (default `False`) |
| `juntonia.crm.mark.lost.wizard` | change | Domain + `_is_allowed_reason()` в `action_confirm` |
| `juntonia_lost_reason_data.xml` | change | `juntonia_tz_catalog=True` на 11 xml_id |
| `juntonia_lost_reason_cleanup.xml` (новый) | add | Деактивация записей без флага ТЗ (идемпотентно) |
| `juntonia_crm_mark_lost_wizard_views.xml` | change | Domain wizard |

**Не менять:** `action_juntonia_admin_close_lead` / `mark_lost`, `_juntonia_apply_lost_reason`, группы Closer.

---

## Слои

| Модуль / файл | Ответственность |
|---------------|-----------------|
| `models/crm_lost_reason.py` | Поле `juntonia_tz_catalog`; default `juntonia_applies_to` оставить для совместимости, в форме настроек скрыть/запретить `both` для новых (опц.) |
| `wizards/juntonia_crm_mark_lost_wizard.py` | Метод `_juntonia_allowed_lost_reason_domain(applies_to)`; проверка в `action_confirm` |
| `wizards/juntonia_crm_mark_lost_wizard_views.xml` | Domain Many2one |
| `data/juntonia_lost_reason_cleanup.xml` | `active=False` для `crm.lost.reason` где `juntonia_tz_catalog` ≠ True |

---

## Контракты

**Domain wizard (канон):**

```text
[
  ('juntonia_tz_catalog', '=', True),
  ('juntonia_applies_to', '=', applies_to),
]
```

`applies_to` — скрытое поле wizard (`lead` \| `opportunity`). Значение `both` в seed **не используется**; штатные записи с `both` **не** получают `juntonia_tz_catalog`.

**Server confirm:**

- `lost_reason_id.juntonia_tz_catalog` must be True
- `lost_reason_id.juntonia_applies_to == applies_to`
- иначе `UserError` (EN)

**Cleanup data (псевдологика):**

- Найти `crm.lost.reason` с `active=True` и `juntonia_tz_catalog=False` → `write({'active': False})`
- Не удалять записи (история `lost_reason_id` / `juntonia_lead_lost_reason_id`).

---

## Точки расширения

- Новая причина ТЗ: запись в `juntonia_lost_reason_data.xml` с `juntonia_tz_catalog=True` и корректным `juntonia_applies_to` + ADR/согласование с заказчиком.
- Отчёты: фильтр по `juntonia_tz_catalog` и `juntonia_applies_to`.

---

## Риски и техдолг

| Риск | Влияние | Митигирование |
|------|---------|---------------|
| Закрытые opp с деактивированной причиной | Отображение имени в старых записях | Не удалять записи; только `active=False` |
| Админ создаёт причину без флага | Не в wizard | Ожидаемо; документировать |
| Значение `both` в поле | Путаница | ADR-026: не использовать в новых данных; optional constraint |
| Обход через другой wizard Odoo | Closer выберет stock | Вне scope; seller wizard скрыт |

---

## Решение (ссылка)

[ADR-DEV-26-001: whitelist `juntonia_tz_catalog` + деактивация штатных](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-26/docs/adr/20261214_DEV-26_ADR-crm-lost-reason-whitelist.md) — дополнение ADR-DEV-1-004, без смены контракта двух wizard’ов.