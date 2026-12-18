# DEV-22 — ТЗ (обязательный Payroll Start Month перед КП)

**Jira:** [DEV-22](https://drfintech.atlassian.net/browse/DEV-22) · протокол **CRM-10**  
**Дата:** 20261214_140553 (Europe/Moscow)  
**Проект:** JuntoYa · Odoo 19 · `addons/juntonia_crm/`  
**Основание:** [пакет аналитика](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-22/20261214_140244_DEV-22_ANALYST-PACKAGE-crm.md)

---

## Назначение

Блокировать Create quotation (и Send при наличии draft), если для payroll-продажи не заполнен **Payroll Start Month** на opportunity — в соответствии с §2.2 ТЗ («с какого месяца готовы начать»).

---

## Термины

| Термин | Определение |
|--------|-------------|
| **Payroll Start Month** | `crm.lead.juntonia_payroll_start_month`, тип Date. |
| **Пустое значение** | `False` / отсутствие даты в записи (ADR-DEV-22-001). |
| **Payroll-продажа** | `juntonia_service_id.code == 'payroll_software'`. |

---

## Функциональные требования

- **ФТ1:** Для opportunity с `juntonia_service_id.code == 'payroll_software'` перед Create quotation — обязательна заполненная `juntonia_payroll_start_month`.
- **ФТ2:** При пустом месяце — `UserError` с текстом: указать заполнить **Payroll Start Month** (английский UI, как модуль).
- **ФТ3:** При валидной дате и прочих проверках — Create проходит.
- **ФТ4:** Для услуг **не** `payroll_software` — проверка месяца **не** выполняется (допущение A1).
- **ФТ5:** `action_juntonia_send_quotation` вызывает **ту же** проверку (на случай draft без валидных данных или legacy draft).
- **ФТ6:** Проверка в **едином** методе `_juntonia_validate_quotation_prerequisites()` вместе с headcount и client type (headcount/type остаются на partner).
- **ФТ7:** Повторное Create на Negotiations (DEV-21) подчиняется тем же правилам.

---

## Нефункциональные требования

- **НФТ1:** Только серверная валидация; XML `required` — опционально (см. E1 владельца).
- **НФТ2:** Не копировать месяц в строки КП/PDF в этом тикете.

---

## Ограничения и допущения

| ID | Тип | Содержание |
|----|-----|------------|
| A1 | **Допущение** | Обязательность **только** для `payroll_software`, не для всех Juntonia opportunities (до ответа Гены G1). |
| A2 | **Допущение** | «Заполнено» = любая валидная `fields.Date` (день в месяце не нормализуем к 1-му числу в DEV-22). |
| A3 | **Допущение** | Поле на **crm.lead**, не на partner. |

---

## Критерии приёмки

1. **Дано** Qualification, payroll, headcount и client type OK, `juntonia_payroll_start_month` пусто, **когда** Create quotation, **тогда** UserError, `sale.order` не создаётся.

2. **Дано** то же с датой, **когда** Create, **тогда** КП создаётся (при прочих OK).

3. **Дано** opportunity с услугой не payroll (если есть seed), **когда** Create, **тогда** ошибки по payroll start month нет.

4. **Дано** заполненный месяц, **когда** Send quotation, **тогда** без регрессии.

5. **Кейс CRM-10:** пустой месяц — блокировка (как критерий 1).

---

## Открытые вопросы

### К Гене

| # | Вопрос | Статус |
|---|--------|--------|
| G1 | Только payroll vs все opportunities | **A1** — только payroll_software |
| G2 | Семантика даты (первый день месяца) | **A2** — любая дата |

### Владельцу

| # | Вопрос | Блокер? |
|---|--------|---------|
| E1 | `required` на форме | Нет (UX) |
| E2 | Текст ошибки | Нет — использовать label поля |

---

## Связанный ADR

- [ADR-DEV-22-001](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-22/docs/adr/20261214_DEV-22_ADR-payroll-start-month-scope.md)