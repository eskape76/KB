---
title: 'Payroll: ставка SRL общая с Valid From и по компании'
tags:
- odoo
- зарплата
- налоги
- jira
visibility: private
---

# Payroll: ставка SRL общая с Valid From и по компании

**Дата фиксации:** 2026-12-24  
**Jira:** [DEV-38](https://drfintech.atlassian.net/browse/DEV-38)  
**Связано:** [DEV-37](https://drfintech.atlassian.net/browse/DEV-37)  
**Контур факта:** TEST `https://erp.juntoya.com`, БД `odoo19db`, модуль `l10n_do_hr_payroll` 19.0.1.0.24

## Суть

Ставка SRL работодателя сейчас одна на весь стенд. Она хранится в кастомной таблице `hr.quotation.calculation`, код `SRL`, поле `contrib`. Эту таблицу нужно доработать: общая ставка с `Valid From` и таблица ставок по компании.

## Как сейчас

- Модель `hr.quotation.calculation` модуля `l10n_do_hr_payroll`.
- Поля: `code`, `value` (потолок), `contrib`, `retention`, `date_from` (`Valid From`), `payslip_config_id`. Поля компании нет.
- Снимок 2026-12-24: SRL `contrib = 1.15`, потолок `92892`, `date_from` пустой.
- У `res.company` поля ставки SRL нет.
- Расчёт читает `get_quotation_calculation("SRL").contrib`.

Потолок SRL — норма TSS и от компании не зависит. Компании отличается процентная ставка.

## Требуемое поведение

1. Общая ставка SRL остаётся в `hr.quotation.calculation` и ведётся версиями с `Valid From`.
2. Таблица ставок SRL по компании, тоже с `Valid From`.
3. Расчёт берёт ставку компании на дату правил. Если своей ставки нет — общая ставка стенда на ту же дату.
4. Потолок SRL остаётся общим.
5. SFS и AFP остаются стендовыми.
6. Смена ставки не переписывает уже посчитанные листы.

## Связанное

- Постановка: `JY-PAY-300/20261224_155313_JY-PAY-300_TZ-srl-rate-per-company.md`
- Ставки по дате периода: `projects/JuntoYa/docs/payroll-stavki-po-date-perioda.md`
- Реестр закона: `projects/JuntoYa/auditor/reestr-zakonodatelstva-do.md`
