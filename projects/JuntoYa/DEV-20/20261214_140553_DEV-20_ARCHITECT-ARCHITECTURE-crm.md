# DEV-20 — архитектура (КП payroll: informational тариф)

**Дата:** 20261214_140553 (Europe/Moscow)  
**ТЗ:** [20261214_140553_DEV-20_ARCHITECT-TZ-crm.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-20/20261214_140553_DEV-20_ARCHITECT-TZ-crm.md)

---

## Контур

```mermaid
flowchart LR
  OPP[crm.lead opportunity]
  ACT[action_juntonia_create_quotation]
  PREP[_juntonia_prepare_quotation_lines]
  SO[sale.order]
  SOL[sale.order.line x3]
  OPP --> ACT --> PREP --> SOL
  ACT --> SO
```

Участвуют: `crm.lead`, `sale.order` / `sale.order.line`, seed-продукты JN-PAY-*, `ir.config_parameter` `juntonia_crm.usd_calculation_rate`, pricelist Juntonia USD.

---

## Метаданные

| Объект | Действие | Назначение |
|--------|----------|------------|
| `crm.lead` / метод `_juntonia_prepare_quotation_lines` | **Изменить** | Третья строка: `price_unit=0` для calc; paid — lic + dep |
| `product.template` JN-PAY-CALC | **Без изменения** | Каталожная цена 2.0 для будущего счёта за расчёт |
| `sale.order.line.juntonia_snapshot_text` | **Использовать** | Снимок тарифа на informational строке |
| Новые поля / модели | **Не вводить** в DEV-20 | Достаточно цены 0 на строке (ADR-001) |

---

## Слои

| Модуль | Ответственность |
|--------|-----------------|
| `juntonia_crm.models.crm_lead` | Сборка vals строк КП; единственная точка правки состава |
| `juntonia_crm.models.sale_order` | Lock sent — без изменений |
| `juntonia_crm.data.product_pricelist_crm_data.xml` | Без изменений (noupdate) |

---

## Детальная логика строк (целевое состояние)

| # | Продукт | qty | price_unit | Вклад в amount_untaxed |
|---|---------|-----|------------|-------------------------|
| 1 | JN-PAY-CALC | headcount | **0.0** | 0 |
| 2 | JN-PAY-LIC | 1 | lst_price (160) | 160 |
| 3 | JN-PAY-DEP | 1 | headcount × rate (24) | 24 |

**Имя строки 1** (пример): `Payroll calculation rate: %s employees x US$%.2f (not charged on this quotation)` — текст уточнить при реализации, смысл: тариф виден, не входит в оплату КП.

**Pricelist:** при `create` строки передавать явный `price_unit` в vals (как сейчас для calc/deposit). Для calc — **0.0**, не полагаться на pricelist item 2.0 для суммы КП.

---

## Точки расширения

- Проверка `juntonia_service_id.code == 'payroll_software'` перед вызовом payroll-сборки строк (сейчас неявно: всегда payroll-продукты; связка с DEV-22).
- Опционально позже: `juntonia_informational` на `sale.order.line` + запрет правки `price_unit` на sent — **не** в DEV-20.
- Будущий счёт за первый расчёт: новая цепочка (Launch) с JN-PAY-CALC по **полной** цене × headcount.

---

## Контракты

- **Вход:** `partner_id.juntonia_headcount`, config rate, xmlid продуктов.
- **Выход:** draft `sale.order` с тремя строками; `amount_untaxed` = lic + dep.
- **События:** `quotation_create` verbose — без изменения формата.

---

## Риски и техдолг

| Риск | Влияние | Митигирование |
|------|---------|---------------|
| Pricelist перезапишет price_unit при последующем `onchange` в UI | Пользователь вручную правит draft и calc снова платный | Редкий путь; informational подпись в name; опционально readonly attrs на calc line в view — вне обязательного scope |
| Дублирование смысла в депозите и calc line | Избыточный текст в PDF | Соответствует §2.2 («численность и тариф» отдельно); ADR-001 |
| QA DEV-1 критерий «3 платные строки» | Ложный регресс | Обновить тест-кейс: 2 paid + 1 zero |
| Исторические US$208 КП | Путаница на стенде | Документировать A3; ответ Гены G3 |

---

## Зависимости

- **DEV-21:** повторное Create на Negotiations должно вызывать **эту же** сборку строк — порядок релиза: DEV-20 до или вместе с DEV-21.
- **DEV-22:** не влияет на состав строк.

---

## Разработчику не делать

- Не удалять JN-PAY-CALC и не менять list_price в XML без отдельной заявки.
- Не вводить миграцию существующих `sale.order` на стенде.
- Не трогать налоги, invoice automation, PDF.