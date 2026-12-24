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

- [Resolución DDG-AR1-2026-00001 PDF](https://dgii.gov.do/legislacion/resoluciones/Documents/DDG-%20AR1-2026-00001.pdf), ordinal QUINTO, прочитан 2026-12-24
- [DGII CA687](https://ayuda.dgii.gov.do/conversations/impuesto-sobre-la-renta-isr/ca687-cul-es-la-escala-salarial-correspondiente-al-ao-2026-del-impuesto-sobre-la-renta-isr/696a664277932619036537b8), solución oficial, база: Ley 11-92 art. 296
- [DGII, Impuesto sobre la Renta](https://dgii.gov.do/cicloContribuyente/obligacionesTributarias/principalesImpuestos/Paginas/impuestoSobreRenta.aspx)

По PDF резолюции и CA687 суммы шкалы 2026:

| Годовая рента | Налог |
|---------------|-------|
| до RD$416,220.00 | 0 |
| 15% сверх 416,220.01 до 624,329.00 | по CA687: с 416,220.01 |
| RD$31,216.00 + 20% сверх 624,329.01 до 867,123.00 | |
| от RD$867,123.01 | RD$79,776.00 + 25% сверх 867,123.01 |

Расхождение границ 0.01 не закрыто. PDF резолюции пишет первый диапазон «hasta RD$416,220.00», второй «Rentas hasta RD$416,220.01 hasta RD$624,329.00» и «15% del excedente de RD$416,220.01». CA687 пишет «desde RD$416,220.01». Страница DGII «Impuesto sobre la Renta» пишет «hasta 416,220.01» для освобождения. Для аудита брать суммы PDF/CA687 и отдельно отмечать расхождение формулировок.

Резолюция датирована «catorce (15) días del mes de enero» 2026; шкала по тексту действует с 1 января по 31 декабря 2026.

Подтверждённые куски удержания, без закрытия полного метода:

- Ley 11-92 art. 307: удерживать по выплатам каждого месяца, по ставке art. 296, в форме регламента.
- Reglamento 139-98 art. 65: удерживать ежемесячно в пропорции к шкале art. 296, с учётом месячной доли годовой exención; иные выплаты того же агента входят в базу.
- Reglamento 139-98 art. 67: удержание по art. 307 применяется к месячному излишку над двенадцатой частью годовой exención.
- Instructivo IR-3 DGII: перед расчётом исключить взносы TSS AFP+SFS; декларация ежемесячно до 10-го числа следующего месяца.

Точная формула «месячная база × 12 → шкала → / 12» в этих текстах прямо не записана. Статус полного метода: `норма не подтверждена`.

Метод удержания ISR за quincena / неделю в этом срезе не подтверждён. Статус: `норма не подтверждена`.

CA687: изменения шкалы по Ley 30-26 art. 10 применяются с налогового года 2027.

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

## Сверхурочные, ночные, праздничные

Источники: Código de Trabajo Ley 16-92, PDF Ministerio de Trabajo [codigo_de_trabajo.pdf](https://mt.gob.do/wp-content/uploads/2024/07/codigo_de_trabajo.pdf); Reglamento 258-93 в том же издании. Прочитано 2026-12-24.

- Art. 149: ночная смена с 21:00 до 07:00.
- Art. 203: сверхурочные до 68 часов в неделю — не менее +35% к стоимости нормального часа; сверх 68 часов — не менее +100%.
- Art. 204: часы ночной смены — не менее +15% к стоимости нормального часа.
- Art. 205: работа в официальный нерабочий день — причитающийся оклад, увеличенный на 100%.
- Reglamento art. 34: стоимость нормального часа для сверхурочных и ночных: день / часы смены; неделя / 5.5 / часы; квинсена / 11.91 / часы; месяц / 23.83 / часы смены.

Как начислять ночную и праздничную надбавку, если час уже входит в месячный оклад, в этих статьях отдельной формулой не расписано. Для месячного фиксированного оклада аудит сверяет обе величины: надбавка 15%/100% и полная ставка 115%/200%.

## Отпуск

Источник: Código de Trabajo arts. 177–184, тот же PDF MT, прочитано 2026-12-24.

- Art. 177 (Закон 97-97): 14 рабочих дней после 1–5 лет; 18 дней после 5 лет; оплата salario ordinario.
- Arts. 179–180: пропорциональная шкала после 5 месяцев.
- Art. 181: отпускные платятся накануне начала отпуска.
- Art. 182: отпуск нельзя заменить компенсацией, кроме случая увольнения без использования.

Как разнести январский листок между обычным окладом и отпускными, и какой делитель дня брать в payroll, в этих статьях не закрыто. Статус разноски в листке: `норма не подтверждена`.

## Что ещё не внесено

Не записывать как факт, пока нет официального источника в этом реестре:

- полный метод месячного удержания ISR и метод за quincena / неделю
- разноска отпускных внутри листка payroll
- оценка дня неоплачиваемой лицензии / прогула
- preaviso и cesantía
- salario mínimo по секторам
- класс риска SRL конкретной компании
- деление месячного оклада на квинсены и недели
- точный состав базы INFOTEP при конфликте Ley 116-80 и SUIR
