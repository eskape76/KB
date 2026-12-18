# DEV-21 — архитектура (gates Create/Send на Negotiations)

**Дата:** 20261214_140553 (Europe/Moscow)  
**ТЗ:** [20261214_140553_DEV-21_ARCHITECT-TZ-crm.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-21/20261214_140553_DEV-21_ARCHITECT-TZ-crm.md)

---

## Контур

```mermaid
stateDiagram-v2
  Qualification --> Negotiations : Send (first)
  Negotiations --> Negotiations : Send (repeat)
  Qualification --> Qualification : Create (draft only)
  Negotiations --> Negotiations : Create (new draft)
```

Кнопки на `crm.lead` → проверка стадии → `sale.order` create/send → опционально `stage_id` write с `juntonia_allow_stage_change`.

---

## Метаданные

| Объект | Действие | Назначение |
|--------|----------|------------|
| `crm.lead._ensure_opportunity_stage` | **Расширить или заменить** | Новый helper `_juntonia_ensure_opportunity_stages(xml_ids, message)` |
| `crm.lead.action_juntonia_create_quotation` | **Изменить** | Разрешить `stage_qualification`, `stage_negotiations` |
| `crm.lead.action_juntonia_send_quotation` | **Изменить** | Те же стадии; условный `write` стадии |
| `crm.lead_views.xml` кнопки | **Опционально** | `invisible` если стадия не в {Qualification, Negotiations} |
| `sale.order` / lock | **Без изменений** | Много sent draft-история уже поддерживается |

---

## Слои

| Модуль | Ответственность |
|--------|-----------------|
| `models/crm_lead.py` | Stage gates, Send idempotency, verbose text |
| `models/sale_order.py` | Lock sent lines |
| `views/crm_lead_views.xml` | UX visibility кнопок (желательно, не блокер) |

---

## Проектируемые методы

### `_juntonia_ensure_opportunity_stages(self, stage_xml_ids, message)`

- `stage_xml_ids`: список строк без префикса модуля, напр. `['stage_qualification', 'stage_negotiations']`.
- `UserError(message)`, если `type != 'opportunity'` или текущая стадия не в списке.

### `_juntonia_allowed_quotation_stage_xml_ids()`

- Возвращает `['stage_qualification', 'stage_negotiations']` — единый список для Create/Send.

### `action_juntonia_send_quotation` (логика стадии)

```
negotiations = env.ref('juntonia_crm.stage_negotiations')
qualification = env.ref('juntonia_crm.stage_qualification')
# ... send order ...
if self.stage_id == qualification:
    self.with_context(juntonia_allow_stage_change=True).write({'stage_id': negotiations.id})
    verbose: "... -> Negotiations."
else:
    verbose: "... Quotation sent (stage unchanged: Negotiations)."
```

Для стадий Contracting+ gate срабатывает **до** send — общее сообщение вида `Create/Send quotation is available from Qualification or Negotiations.`

### Валидация перед Create/Send (стык DEV-22)

- Вынести в `_juntonia_validate_quotation_prerequisites()` (реализуется в DEV-22; DEV-21 **вызывает** из Create и Send).

---

## Точки расширения

- Поле `juntonia_superseded` или `state=cancel` для старых sent — **не** в фазе 1 (ADR-001).
- Поле `juntonia_active_quotation_id` на lead — позже для expected revenue.

---

## Контракты

- **Create:** без смены `stage_id`.
- **Send:** `order.state=sent`, `juntonia_sent_locked=True`; стадия — по матрице ТЗ.
- **Verbose:** `step_code` `quotation_send` сохраняется; текст отражает фактический переход.

---

## Риски и техдолг

| Риск | Влияние | Митигирование |
|------|---------|---------------|
| Несколько draft; Send берёт последний | Отправят не тот draft | Документировать; будущий UX выбора draft |
| Кнопки видны на Contracting | UserError после клика | Optional view attrs |
| DEV-20 не в проде | Повторное КП с US$208 | Релиз DEV-20 первым или вместе |

---

## Зависимости

- **DEV-20:** состав строк нового КП.
- **DEV-22:** общий prerequisite helper.

---

## Разработчику не делать

- Не cancel старые sent автоматически.
- Не менять `action_juntonia_create_contract` gates.
- Не реализовывать expected revenue в этом тикете.