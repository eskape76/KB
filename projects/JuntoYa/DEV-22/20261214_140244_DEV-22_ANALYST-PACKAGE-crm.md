# DEV-22 — данные для ТЗ (валидация Payroll Start Month перед КП)

**Jira:** [DEV-22](https://drfintech.atlassian.net/browse/DEV-22) · протокол **CRM-10**  
**Дата пакета:** 20261214_140244 (Europe/Moscow)  
**Проект:** JuntoYa · Odoo 19 · модуль `addons/juntonia_crm/`  
**Паспорт стиля Odoo:** нет.

---

## Контекст

Приёмка: нажали **Create quotation** с **пустым** полем Payroll Start Month — КП **S00010** создалось. Ожидали блокировку с просьбой заполнить месяц старта payroll.

Просмотрено: Jira, триаж; ТЗ §2.2; `crm_stage_data.xml` (requirements на Qualification); `crm_lead.py` (`juntonia_payroll_start_month`, валидации Create quotation); views.

---

## Назначение (черновик)

Перед созданием КП для payroll-продажи требовать заполненный **месяц старта payroll** на продаже; при пустом значении — понятная ошибка, КП не создаётся.

---

## Термины

| Термин | Определение |
|--------|-------------|
| **Payroll Start Month** | Поле на opportunity: `juntonia_payroll_start_month`, тип **Date**, подпись UI «Payroll Start Month» (`crm_lead_views.xml`). |
| **С какого месяца готовы начать** | Обязательное поле квалификации payroll в ТЗ §2.2 («срок в КП»). |

---

## Границы

**В scope:**

- Серверная проверка в **Create quotation** (и согласованно в **Send**, если Send без предварительного Create недопустим при пустом поле).
- Сообщение пользователю на английском UI (как текущие `UserError` модуля).
- Область: продажи с услугой **payroll** (`juntonia.crm.service` code `payroll_software` в seed).

**Вне scope:**

- Копирование месяца старта в строки КП / PDF (если ещё не реализовано — отдельно).
- Валидация для **job site** / **outstaffing** до уточнения Гены.
- `required="1"` только в XML без серверной проверки — недостаточно для приёмки (нужен gate как у headcount).

---

## Исходные данные и источники

| Источник | Вывод |
|----------|--------|
| **ТЗ §2.2** | Квалификация payroll: «С какого месяца готовы начать» — **да**, срок в КП. |
| **`crm_stage_data.xml`** | Текст requirements Qualification упоминает payroll start month. |
| **`juntonia_payroll_start_month`** | `fields.Date`, **без** `required=True`, без проверки в `action_juntonia_create_quotation`. |
| **`action_juntonia_create_quotation`** | Проверяет `partner_id.juntonia_headcount`, `partner_id.juntonia_client_type_id`; **не** payroll start month. |
| **Протокол CRM-10** | КП с пустым полем — дефект. |

---

## Допущения

- «Пустое» = `False` в Odoo Date (не задано); значение «первый день месяца» с осмысленной датой — **заполнено** (формат уточнить у Гены).
- Проверка только при `type == 'opportunity'` и Create quotation через Juntonia action.
- Поле на **продаже**, не на `res.partner` (профиль общий; месяц старта — квалификация продажи по ТЗ).

---

## Черновик критериев приёмки

1. **Дано** opportunity Qualification, payroll service, headcount и client type заполнены, `juntonia_payroll_start_month` пусто, **когда** Create quotation, **тогда** UserError с указанием заполнить Payroll Start Month, запись `sale.order` **не** создаётся.

2. **Дано** то же с валидной датой месяца старта, **когда** Create quotation, **тогда** КП создаётся (при прочих проверках).

3. **Дано** opportunity с услугой **не** payroll (если Гена подтвердит исключение), **когда** Create quotation, **тогда** поведение по правилам услуги [не определено, требует уточнения Гены].

4. **Дано** заполненный месяц старта, **когда** Send quotation, **тогда** регрессия отправки без новых ошибок.

---

## Открытые вопросы

### К Гене

- [ ] Обязательность **только** для услуги Payroll / `payroll_software` или для **любой** Juntonia-opportunity?
- [ ] Семантика поля: любая дата в месяце или только первый день; что считать пустым при defaults Odoo?

### Владельцу

- [ ] Дублировать `required` в форме opportunity (UX) в дополнение к серверной проверке — да/нет?
- [ ] Текст ошибки: оставить техническое имя поля «Payroll Start Month» или локализованная фраза из ТЗ?

---

## Передаю архитектору

ТЗ на обязательность `juntonia_payroll_start_month` при Create quotation для payroll: условие по услуге, формат даты, согласование с DEV-21 (повторное КП).