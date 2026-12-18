# DEV-22 — архитектура (валидация Payroll Start Month)

**Дата:** 20261214_140553 (Europe/Moscow)  
**ТЗ:** [20261214_140553_DEV-22_ARCHITECT-TZ-crm.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-22/20261214_140553_DEV-22_ARCHITECT-TZ-crm.md)

---

## Контур

```mermaid
flowchart TD
  CQ[action_juntonia_create_quotation]
  SQ[action_juntonia_send_quotation]
  V[_juntonia_validate_quotation_prerequisites]
  CQ --> V
  SQ --> V
  V -->|payroll + empty date| ERR[UserError]
  V -->|OK| NEXT[create order / send]
```

---

## Метаданные

| Объект | Действие | Назначение |
|--------|----------|------------|
| `crm.lead._juntonia_validate_quotation_prerequisites` | **Добавить** | Единый gate: partner, headcount, client type, payroll month |
| `crm.lead.action_juntonia_create_quotation` | **Изменить** | Вызов helper вместо дублирования проверок |
| `crm.lead.action_juntonia_send_quotation` | **Изменить** | Вызов helper в начале |
| `juntonia_payroll_start_month` | **Без изменения поля** | Остаётся необязательным в ORM; обязательность — в action |
| `crm_lead_views.xml` | **Опционально** | `required` при payroll service — по E1 |

---

## Слои

| Модуль | Ответственность |
|--------|-----------------|
| `models/crm_lead.py` | Prerequisite validation |
| `data/juntonia_service_data.xml` | Код `payroll_software` — эталон условия |

---

## Контракт `_juntonia_validate_quotation_prerequisites`

Порядок проверок (сохранить существующие сообщения для partner/headcount/type):

1. `partner_id` обязателен.
2. `partner_id.juntonia_headcount` > 0 — существующий текст.
3. `partner_id.juntonia_client_type_id` — существующий текст.
4. Если `self.juntonia_service_id.code == 'payroll_software'` (guard если service не задан — шаг 4 skip):  
   if not `self.juntonia_payroll_start_month`: `UserError('Payroll Start Month is required before creating a quotation.')`  
   (для Send допустить тот же текст с «sending» — единый текст допустим: «before creating or sending»).

**Не** проверять service на Create, если в будущем появятся другие сценарии `_juntonia_prepare_quotation_lines` — пока payroll-only сборка; при отсутствии service skip шаг 4.

---

## Точки расширения

- Нормализация к первому дню месяца при `write` — отдельно по G2.
- Копирование месяца в `order` / snapshot / PDF — отдельный тикет.
- Job site / outstaffing — другие поля квалификации.

---

## Риски

| Риск | Митигирование |
|------|---------------|
| DEV-21 merged без DEV-22 | Send на Negotiations с пустым месяцем | Включить helper в оба action в одном PR или DEV-22 сразу после |
| Legacy draft S00010 без месяца | Send заблокируется | Ожидаемо; старые draft правят вручную |

---

## Зависимости

- **DEV-21:** вызывает тот же helper на Negotiations.

---

## Разработчику не делать

- Не делать поле `required=True` в модели без согласования (ломает save opportunity на ранних стадиях).
- Не валидировать payroll month на partner.