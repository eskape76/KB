# DEV-21 — ТЗ (повторное КП на Negotiations)

**Jira:** [DEV-21](https://drfintech.atlassian.net/browse/DEV-21) · протокол **CRM-14**  
**Дата:** 20261214_140553 (Europe/Moscow)  
**Проект:** JuntoYa · Odoo 19 · `addons/juntonia_crm/`  
**Основание:** [пакет аналитика](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-21/20261214_140244_DEV-21_ANALYST-PACKAGE-crm.md)

---

## Назначение

Разрешить продавцу на стадии **Negotiations** создавать и отправлять **новое** коммерческое предложение кнопками Juntonia, сохраняя историю предыдущих sent-КП; повторный **Send** не меняет стадию, если продажа уже на Negotiations.

---

## Термины

| Термин | Определение |
|--------|-------------|
| **Первый Send** | Первый успешный `action_juntonia_send_quotation` с opportunity на **Qualification** → переход на Negotiations (§2.2). |
| **Повторный Send** | Send при `stage_id == Negotiations` → стадия **без изменений** (§2.3). |
| **Актуальное КП** | Последнее по времени отправленное (максимальный `id` среди `state=sent` на opportunity) — бизнес-смысл; отдельное поле в фазе 1 **не** вводим. |

---

## Функциональные требования

- **ФТ1:** `action_juntonia_create_quotation` доступен на стадиях **Qualification** и **Negotiations** (для `type=opportunity`).
- **ФТ2:** `action_juntonia_send_quotation` доступен на **Qualification** и **Negotiations**.
- **ФТ3:** При Send с **Qualification** — после отправки `stage_id` → **Negotiations** (регрессия §2.2).
- **ФТ4:** При Send с **Negotiations** — `stage_id` **остаётся Negotiations**; verbose не утверждает переход Qualification→Negotiations.
- **ФТ5:** Create всегда создаёт **новый** `sale.order`; существующие sent-КП остаются `state=sent`, `juntonia_sent_locked=True`.
- **ФТ6:** Send выбирает **последний** draft по `id` среди `state=draft` и `not juntonia_sent_locked` (как сейчас).
- **ФТ7:** На стадиях **Contracting** и далее (по xmlid после Negotiations в воронке) Create/Send **запрещены** с понятным `UserError` — допущение A2 до ответа Гены.
- **ФТ8:** Те же предварительные проверки, что на Create (partner, headcount, client type; payroll start month после DEV-22) — на **Create** и **Send**.
- **ФТ9:** Новые КП на Negotiations используют состав строк из **DEV-20** (после его релиза).

---

## Матрица стадий × действий

| Стадия | Create quotation | Send quotation | Смена стадии при Send |
|--------|------------------|----------------|------------------------|
| Qualification | Да | Да | → Negotiations |
| Negotiations | Да | Да | Нет |
| Contracting, Awaiting Payment, Launch, Won, Lost | **Нет** | **Нет** | — |

---

## Нефункциональные требования

- **НФТ1:** Stage gates только через Python (views опционально — см. архитектуру).
- **НФТ2:** Совместимость с `juntoya_allow_stage_change` и ADR-DEV-1-001 по смене стадий.

---

## Ограничения и допущения

| ID | Тип | Содержание |
|----|-----|------------|
| A1 | **Допущение** | Предыдущие sent-КП после нового Send: **остаются sent**, не cancel (ADR-DEV-21-001). |
| A2 | **Допущение** | Create/Send на Contracting+ **запрещены** (до ответа Гены G2). |
| A3 | **Допущение** | Штатное меню Sales «New Quotation» — достаточно **серверного** запрета `sale.order.create` (уже есть); скрытие UI — не блокер. |
| A4 | **Допущение** | Индикатор «текущее КП» на форме opportunity — **не** в scope; список заказов Odoo. |
| A5 | **Допущение** | Пересчёт expected revenue по последнему sent — **отдельный** тикет. |

---

## Критерии приёмки

1. **Дано** Negotiations, есть sent S₁, **когда** Create quotation, **тогда** новый draft S₂, S₁ без изменений.

2. **Дано** draft S₂ на Negotiations, **когда** Send quotation, **тогда** S₂ sent+locked, стадия Negotiations, verbose без ложного перехода с Qualification.

3. **Дано** Qualification, **когда** первый Send, **тогда** Negotiations (регрессия).

4. **Дано** sent S₁ и S₂ (S₂ новее), **когда** список заказов opportunity, **тогда** оба видны; актуальное — S₂.

5. **Дано** Negotiations, **когда** Create без обязательных полей, **тогда** те же ошибки, что на Qualification.

---

## Открытые вопросы

### К Гене

| # | Вопрос | Статус |
|---|--------|--------|
| G1 | Статус старого sent после нового Send | **A1** — остаётся sent |
| G2 | Create/Send на Contracting+ | **A2** — запрет |
| G3 | Скрыть New Quotation в UI | **A3** — не обязательно |

### Владельцу

| # | Вопрос | Блокер? |
|---|--------|---------|
| E1 | Индикатор текущего КП | Нет |
| E2 | Expected revenue | Нет |

---

## Связанный ADR

- [ADR-DEV-21-001](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-21/docs/adr/20261214_DEV-21_ADR-superseded-quotations.md)