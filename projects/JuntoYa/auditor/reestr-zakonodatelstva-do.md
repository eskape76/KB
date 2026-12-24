---
title: Реестр законодательства DR для payroll
tags:
- odoo
- зарплата
- налоги
- юридическое
visibility: private
---

# Реестр законодательства DR для payroll

Срез источников: 2026-12-24. Настройки Odoo и файлы клиента нормой не являются.

Надёжный источник: официальная страница или акт органа. Если источник молчит или расходится, статус `норма не подтверждена`.

## TSS: ставки

Источник: [TSS, Preguntas frecuentes, вопрос 13](https://tss.gob.do/preguntas-frecuentes/), прочитано 2026-12-24.

| Страхование | Работник | Работодатель |
|-------------|----------|--------------|
| SFS | 3.04% | 7.09% |
| SVDS / AFP | 2.87% | 7.10% |
| SRL | не удерживается | 1% фиксированно плюс 0.10–0.30% по фактору риска IDOPPRIL |

Конкретный процент SRL компании без класса риска не фиксируется. Значения 1.15% и 1.20% оба лежат внутри коридора 1.10–1.30%, но это не замена классу риска.

## TSS: потолки с 2026-02-01

Источники:

- [TSS, Preguntas frecuentes, вопрос 14](https://tss.gob.do/preguntas-frecuentes/), эффективность 01/02/2026
- [TSS, nuevos topes](https://www.tss.gob.do/tss-informa-nuevos-topes-de-cotizacion-del-regimen-contributivo-del-sdss/)
- [Presidencia, 2025-04-03](https://www.presidencia.gob.do/noticias/tesoreria-de-la-seguridad-social-informa-nuevos-topes-de-cotizacion-para-el-regimen), со ссылкой на Resolución 01-2025

| Показатель | С 2026-02-01 |
|------------|--------------|
| SMN для потолков | RD$23,223.00 |
| SRL, 4 SMN | RD$92,892.00 |
| SFS, 10 SMN | RD$232,230.00 |
| SVDS, 20 SMN | RD$464,460.00 |

## TSS: потолки до 2026-02-01

Источник: [Presidencia, 2025-04-03](https://www.presidencia.gob.do/noticias/tesoreria-de-la-seguridad-social-informa-nuevos-topes-de-cotizacion-para-el-regimen). Потолки первой фазы Resolución 01-2025 действовали с уведомлений за апрель 2025 и оставались в силе до 2026-02-01.

| Показатель | До 2026-02-01 |
|------------|---------------|
| SMN для потолков с 2025-04-01 | RD$21,674.80 |
| SRL | RD$86,699.20 |
| SFS | RD$216,748.00 |
| SVDS | RD$433,496.00 |

Для января 2026 применяются эти потолки, не февральские.

## TSS: что входит в базы SUIR

Источник: [TSS FAQ, вопрос 20](https://tss.gob.do/preguntas-frecuentes/).

| Поле | Состав по TSS |
|------|----------------|
| Salario cotizable Seguridad Social | salario ordinario + comisiones + vacaciones por ley |
| Salario ISR | salario ordinario + comisiones |
| Salario INFOTEP | salario ordinario + comisiones |
| Otras remuneraciones | incentivos + vacaciones por ley + horas extras + bonos vacacionales + bonificaciones y otras retribuciones complementarias |
| Ingresos exentos del ISR | regalía pascual + preaviso + cesantía + viáticos |

Это поля отчётности SUIR. Как конкретный код начисления Odoo попадает в базу, реестр сам по себе не решает: нужна сверка правила и нормы.

## ISR asalariados 2026

Основные источники:

- [DGII CA687](https://ayuda.dgii.gov.do/conversations/impuesto-sobre-la-renta-isr/ca687-cul-es-la-escala-salarial-correspondiente-al-ao-2026-del-impuesto-sobre-la-renta-isr/696a664277932619036537b8), solución oficial, база: Ley 11-92 art. 296, Resolución DDG-AR1-2026-00001
- [DGII, Impuesto sobre la Renta](https://dgii.gov.do/cicloContribuyente/obligacionesTributarias/principalesImpuestos/Paginas/impuestoSobreRenta.aspx)

По CA687:

| Годовая рента | Налог |
|---------------|-------|
| до RD$416,220.00 | 0 |
| RD$416,220.01 – RD$624,329.00 | 15% сверх 416,220.01 |
| RD$624,329.01 – RD$867,123.00 | RD$31,216.00 + 20% сверх 624,329.01 |
| от RD$867,123.01 | RD$79,776.00 + 25% сверх 867,123.01 |

Расхождение источников, не закрывать догадкой: страница DGII «Impuesto sobre la Renta» пишет границы `hasta 416,220.01`, `hasta 624,329.01` и `desde 416,220.01` / `desde 624,329.01`. CA687 и формулировка CA687 для 15% «excedente de RD$416,220.01» расходятся с этой страницей на 0.01. Для аудита брать шкалу CA687 и отдельно отмечать расхождение страницы DGII, пока PDF Resolución DDG-AR1-2026-00001 не сверен.

CA687: изменения шкалы по Ley 30-26 art. 10 применяются с налогового года 2027.

Метод месячного удержания ISR (проекция месяц × 12, YTD или иной) в этом срезе **не подтверждён** официальным источником. Статус: `норма не подтверждена`.

## INFOTEP

Источники:

- [INFOTEP, financiamiento](https://infotep.gob.do/sobre-nosotros/financiamiento/): 1% месячных зарплат и 0.5% с utilidades anuales, Ley 116-80 art. 24
- [Ley 116-80 PDF](https://infotep.gob.do/wp-content/uploads/2026/03/Ley-116-80.pdf): 1% planillas de sueldos o salarios fijos; 1/2% с utilidades y bonificaciones, удерживает работодатель и вносит вместе с квотой раз в год

Точный состав «salarios fijos» против комиссий и бонусов для конкретного расчёта Odoo в этом срезе не разобран до текста закона построчно. Поле SUIR TSS говорит: Salario INFOTEP = salario ordinario + comisiones. При конфликте не выбирать удобную сторону молча.

## Regalía pascual

Источник: Código de Trabajo, Ley 16-92, arts. 219–222, PDF Ministerio de Trabajo: [codigo_de_trabajo.pdf](https://mt.gob.do/wp-content/uploads/2024/07/codigo_de_trabajo.pdf).

- Art. 219: в декабре работодатель платит duodécima parte обыкновенной зарплаты, заработанной за календарный год. Исключаются сверхурочные и участие в прибылях. Потолок: пять минимальных зарплат, если стороны не договорились о большей сумме.
- Art. 220: выплата не позже 20 декабря; неполный год — пропорционально.
- Art. 222: regalía не облагается ISR. TSS FAQ относит regalía pascual к ingresos exentos del ISR.

Какой именно «salario mínimo» брать для потолка пяти минимумов, в этом срезе не подтверждено отдельным актом. Статус потолка в деньгах: `норма не подтверждена`.

Модуль Odoo может принимать regalía входом REPA. Это механизм ввода, не норма закона.

## Что ещё не внесено

Не записывать как факт, пока нет официального источника в этом реестре:

- сверхурочные и ночные
- отпускные
- preaviso и cesantía
- salario mínimo по секторам
- класс риска SRL конкретной компании
- метод удержания ISR за quincena
