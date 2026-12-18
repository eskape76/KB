# Протокол понимания — ответ Codeando (Victor) на Q1–Q10

| Поле | Значение |
|---|---|
| Версия | **v0.1** |
| Дата | 2026-10-01 |
| Статус | **черновик к согласованию с клиентом / перед ответом Victor** |
| Письмо | Victor Pérez `<vperez@codeando.com.do>`, **25.09.2026 13:01**, тема `Re: APS 2026 — Odoo vs Excel payroll questions (answers only)` |
| Вложение | `APS 2026 — Response to Q1–Q10 (Odoo vs Excel discrepancy pack).pdf` (локально: `APS/victor-reply-attachments/`) |
| Область | Company 11 · structure 4 · Pay Runs 25–40 · янв–авг 2026 · **код не меняли** |
| Встреча предложена | **пт 02.10.2026, 09:00 DR** (AST = наше локальное) |

Связанные материалы: [odoo-vs-excel-payroll-discrepancies-2026-ru.md](./odoo-vs-excel-payroll-discrepancies-2026-ru.md), [ошибки-расчёта-алисии.md](./ошибки-расчёта-алисии.md), [протокол-понимания-v0.1.md](./протокол-понимания-v0.1.md).

---

## 0. Суть письма (1 абзац)

Victor подтвердил арифметику модуля на всех 74 payslip (COTSS / COTDGII / ISR = 0.00 vs реконструкция). Большая часть расхождений с Excel — **ошибка базы TSS в Excel** (комиссии не в базе) и **непоследовательный дневной фактор**. Подтверждены **дефекты модуля**: ISR при увольнении внутри месяца (Francis +1 074.96), приоритет `DLAB` над `REAL`, искажение ISR-базы в P1 из inputs, SRL с половины оклада. Главный открытый вопрос клиенту — **что такое `INC` по договору** (фиксированная оплата vs переменный incentive). Код **не трогали**; правки готовы после нашего approve. Просят слот **пт 02.10 / 09:00 DR**.

---

## 1. Перевод / сжатие ответов Q1–Q10

| ID | Вердикт Victor | Смысл по-русски | Наше понимание |
|---|---|---|---|
| **Q1** | Модуль прав; вопрос к данным `INC` | `COTSS` = категория `SALARIO` (APAGAR, COM, PVAC, VAC, HNI) по Res. 72-03. `INC` в `OREM` → в GROSS и ISR, **не** в TSS/INFOTEP — так задумано для incentive. Но в APS `INC` 16/16 quincenas **одинаковой** суммой → если это фиксированная договорная оплата, код должен быть в `SALARIO`, не в `INC`. | Согласны с классификацией **правила**. По факту Alicia «otros fijos» = фиксированные extras → это Finding A, не баг формулы. |
| **Q2** | Модуль прав | AFP/SFS = COTSS × 2.87% / 3.04%; потолки не задействованы. Δ vs Excel ≈ комиссии до цента (+4 059.52 AFP). Excel занизил cotizable base на **RD$144 959.30** YTD. | Принимаем: дельта TSS по комиссиям — **ошибка Excel**, не Odoo. |
| **Q3** | Модуль прав | `INFE` = 0.5% × `BONOS` (Ley 116-80), сторона сотрудника. Excel строки нет. DGII: этот 0.5% **не** вычитается из базы ISR (в отличие от AFP/SFS). | Принимаем; дельта нетто на бонусных месяцах — ожидаема. |
| **Q4** | **Дефект** | Francis март: P1 удержала ISR −1 074.96 при годовой проекции «полного месяца»; P2 (1 день) ниже порога → корректировка вниз **не сработала**. Правильный ISR марта = **0**. Уже удержанные 1 074.96 **должны сотруднику**, если settlement шёл с этих цифр. Фикс готов. | Согласны. Approve фикса. Отдельно решить возврат Francis. |
| **Q5** | Не дефект на периоде; риск есть | Lookup `previous_payslip` только по `paid`. На янв–авг влияния нет (P1 к 15-му уже paid). Риск: P2 при ещё `validated` P1 → пустой lookup, теряется накопленная база/удержание. Фикс по approve. | Принимаем объяснение. Approve фикса статуса (`validated` тоже считать предыдущей) — иначе операционный риск в бою. |
| **Q6** | Приоритет спорный; фикс по confirm | `DLAB` **не** авто-инжектится из пропорции контракта — только из approved `payslip.input.import`. Но если оба input есть, **`DLAB` бьёт `REAL`**. Рекомендация: **`REAL` > `DLAB`**. Impact: 3 payslip, **RD$13.13** гросс. | Подтверждаем желаемый приоритет: **`REAL` важнее `DLAB`**. |
| **Q7** | Модуль прав (23.83) | Divisor DO = **23.83** (и 11.91 semi). Excel: 30 дней на входы апр/июн и 23.83 на выход Francis — непоследователен. Δ гросс −13.14 отсюда. | Принимаем 23.83 как норму модуля. Эталон Alicia по 30-дневным входам — **дельта протокола**, не баг. |
| **Q8** | Не модуль | Excel `net_paid` не вычел PRE 500 у Kenia январь. | Уже знали; закрыто. |
| **Q9** | Таблица + intentional split | Матрица: APAGAR/COM → TSS+ISR+INF; INC/BONOS/BVAC → только ISR (не TSS/INF). `COTINF` = `COTSS`. Split TSS≠ISR задуман (Res. 72-03 vs taxable remun.). Excel по Kenia июнь неправ оба пути: vacaciones cotizable (`PVAC`/`VAC`), а `BVAC` (bono) — нет. Caveat: половина PRE/SEC попадает в ISR-базу P1 → Finding B. | Матрицу принимаем. `BVAC` вне TSS в Odoo — ок по их модели; Excel ошибочно клал prima в TSS. |
| **Q10** | Алгоритм описан | P1: COTSS+OREM + проекция полного месяца + ½ loaded inputs − TSS факт/проект. P2: COTSS(P1+P2)+OREM(P1+P2)−TSSE(P1+P2) через prior slip + accumulation. Год: COTDGII×12 → шкала → /12; P1 половина, P2 нетто. BONOS без особого lump-sum. «Сходимость 0.01» = компенсация внутри месяца, не валидация. Закрываются 36/37 месяцев; не закрывается только Francis март (=Q4). | Поняли. Совпадение Mercedes апр. bono — та же проекция ×12, не «умное» сглаживание. |

---

## 2. Доп. находки (вне Q)

| ID | Суть | Деньги / риск | Наше решение (предложение) |
|---|---|---|---|
| **A. INC** | Одинаковая сумма 16 quincenas; Alicia 16 500/мес, Mercedes 25 000, Kenia 10 000 → 20–31% фикса вне cotizable. YTD INC **430 251.78**. Retro оценка: ~**25 400** employee-side + ~**97 000** с работодателем (янв–авг), плюс базы cesantía / regalía / vacation. | Юридический / TSS | **Переадресовать Алисии** (автор Excel) — §5a. До её ответа Victor: «ждём подтверждения клиента, код `INC` не трогаем». Counsel — только если она скажет «фикс, но вне TSS» или будет спор. |
| **B. ISR base P1** | В P1 в базу ISR входит **½ всех loaded inputs без фильтра** → займы/страховка раздувают taxable; часть earnings дважды. Месячный итог чинит P2; без P2 = Q4. | Связано с Q4 | **Approve** фикса. |
| **C. SRLC** | SRL с **половины contract wage**, не с cotizable. 19/74 slips; YTD 16 870.50 vs 18 136.38 → недобор **1 265.88**. На нетто сотрудника не влияет; бьёт бухгалтерию и отчёт работодателя. | Работодатель | **Approve** фикса. |
| **D. Потолки** | Config: SVDS 387 050 / SFS 193 525 / SRL 77 410 vs Res. 01-2025 с 01.02.2026: 464 460 / 232 230 / 92 892. На янв–авг эффекта нет. | Config | **Approve** обновление config до первого high-salary hire. |
| **E. Ley 30-26 / ISR 2027** | Шкала 2026 ок. С 2027: exemption 480 000, 5 brackets, top 27%, индексация. | Config 2027 | Принять план: предложение до первой номины 2027. |

---

## 3. Сводка статусов (как у Victor + наш OK)

| Класс | Пункты | Действие клиенту |
|---|---|---|
| Модуль прав, Excel неправ / дельта протокола | Q1 (правило), Q2, Q3, Q7, Q9 | Принять; в сверках пометить «Excel-side» |
| Подтверждённый дефект, фикс готов | **Q4, Q6, B, C** (+ рекомендуем **Q5**) | **Approve** → тест на копии БД → diff янв–авг → потом прод |
| Не дефект на факте периода | Q8; Q5 без delayed payment | Закрыть / принять риск |
| Нужен ввод клиента | **Finding A (INC)** | Решение + counsel до любых правок |
| Config по инструкции | D, E | Approve D сейчас; E в плане 2027 |

---

## 4. Что мы уже «сами поняли» (вывод аналитика)

1. **Сверка Alicia vs Odoo в целом валидна:** начисления совпали; расхождение нетто ~9 205 в основном = лишний TSS с комиссий (модуль прав) + INFE с бонусов + ISR Francis + мелочь DLAB/30.
2. **Excel нельзя считать эталоном TSS/INFOTEP/ISR-на-увольнении.** Эталон Alicia остаётся для *ввода* начислений; для взносов/налога ориентир — модуль после фиксов Q4/B/C/Q5/Q6.
3. **`INC` как «otros fijos» — главная бизнес-дыра**, не техническая: модуль честно не кладёт incentive в TSS; данные APS выглядят как зарплата под чужим кодом. Это стыкуется с [ошибки-расчёта-алисии.md](./ошибки-расчёта-алисии.md) §1 (TSS только с оклада).
4. **Ничего не менять в проде**, пока не дадим письменный approve списком пунктов и не увидим diff на копии.

---

## 5. Порядок ответа Victor (содержание)

1. **Спасибо + подтверждение прочтения** PDF.
2. **Встреча:** подтвердить / предложить альтернативу (слот = завтра 02.10 09:00 DR — если ок для Tatiana/Liya/Boris/Gennady).
3. **Approve пакета фиксов:** Q4, Q5 (lookup `validated`+`paid`), Q6 (`REAL` > `DLAB`), B, C; config D.
4. **Процесс:** сначала копия БД → recompute янв–авг → показать diff → без нашего OK в прод не выкатывать (как они и написали).
5. **Finding A:** **переадресуем Алисии** (она вела Excel) — см. §5a. Victor пока говорим: ждём подтверждения клиента по договорной природе `INC`; до ответа **не просим** перенос в `SALARIO` / ретро.
6. **Q7:** принимаем 23.83; Excel 30-day — зафиксированная дельта клиента, не требование сменить divisor.
7. **Francis Q4:** отдельно уточним у клиента, был ли settlement с ISR 1 074.96 и нужен ли возврат/корректировка.
8. **E:** ок, ждём предложение ближе к 2027.

---

## 5a. Finding A → вопрос Алисии (до ответа Victor / на параллели)

**Почему ей:** колонка «otros ingresos fijos» и решение **не** класть их в базу AFP/SFS — из её файла. Разработчик только спросил: это переменный incentive или фиксированная договорная оплата под кодом incentive.

**Факты, которые ей показать:**

| Сотрудник | Оклад / мес | Otros fijos / мес (`INC`×2) | Доля extras в «фиксе» |
|---|---:|---:|---:|
| Alicia Paulino | 20 000 | 16 500 | ~45% |
| Mercedes Romero | 55 000 | 25 000 | ~31% |
| Kenia Pacheco | 40 000 | 10 000 | ~20% |

16 из 16 quincenas — **одна и та же** сумма; при выходе Francis пропорционально обрезали как оклад. В Odoo код `INC` = не cotizable (так задумано для incentive). Victor: если по смыслу это постоянная оплата → по Res. 72-03 должно быть в зарплатной базе TSS; оценка ретро янв–авг ~RD$25 400 сотрудник + ~RD$97 000 с работодателем.

**Что нужно от неё (да/нет + 1 фраза):**

1. Эти «otros ingresos fijos» — **фиксированная часть компенсации по договору/согласованию** (каждый период одна сумма), или **переменный incentivo**, который случайно вышел ровным?
2. Почему в Excel они **в ISR**, но **не в AFP/SFS** — осознанное правило или упрощение файла?
3. Можно ли для Odoo/TSS считать их **ordinary salary** (перенос с `INC` в cotizable), или юридически/по договорённости с людьми это именно incentive вне cotización?
4. Если перенос в cotizable — ретро янв–авг делать или только forward?

**Черновик ей (RU):**

```text
Алисия, привет.

По сверке Odoo vs твой Excel разработчик поднял вопрос по колонке «otros ingresos fijos»
(у нас в Odoo это код INC): Alicia 8 250×2, Mercedes 12 500×2, Kenia 5 000×2 — одна сумма
все 16 quincenas янв–авг.

В модуле INC = incentivo: в налог идёт, в TSS (AFP/SFS) — нет. Если по смыслу это
фиксированная часть оплаты, а не переменный бонус, по их мнению (Res. 72-03) сумма
должна быть в базе cotización; оценка доначислений за 8 мес. порядка ~25 400 RD$
с сотрудников и ~97 000 с работодателем.

Нужно твоё понимание как автора расчёта:
1) это фикс по договорённости или переменный incentivo?
2) исключение из AFP/SFS в Excel — намеренно?
3) для Odoo оставляем вне TSS или переносим в ordinary salary?
4) если перенос — только вперёд или ещё ретро янв–авг?

От этого зависит, что ответим Codeando на Finding A. Спасибо.
```

---

## 6. Черновик письма Victor (EN)

```text
Subject: Re: APS 2026 — Odoo vs Excel payroll questions (answers only)

Hi Victor,

Thank you for the Q1–Q10 pack — we read it in full and compared it with our Excel reconciliation.

Meeting: Friday 2 October, 09:00 DR time works for us. [OR: please propose an alternative — …]

Approvals (apply and test on a DB copy first; no production change until we review the Jan–Aug diff):
- Q4 — ISR on incomplete final quincena (termination / mid-month drop below exemption)
- Q5 — previous_payslip lookup: treat validated (and paid) as eligible prior slips
- Q6 — precedence REAL over DLAB (confirmed)
- Finding B — first-quincena ISR base filtering of loaded inputs
- Finding C — SRLC base on actual cotizable salary
- Finding D — update SVDS / SFS / SRL ceilings to Res. 01-2025

Accepted as module-correct / Excel-side: Q1 (rule design), Q2, Q3, Q7, Q8, Q9, Q10.

Finding A (INC): in the APS source file these amounts are labeled “otros ingresos fijos” and were paid every quincena at a fixed amount (Alicia 16,500/mo, Mercedes 25,000, Kenia 10,000). We are confirming the intended treatment with the Client’s payroll author (Alicia) before we ask for any concept remapping or retro. Please do not change INC handling until then.

Q7: we accept 23.83 as the module standard; we will keep the Excel 30-day hire proration as a documented client-side delta, not a request to change the divisor.

Separately we will confirm with the Client whether Francis Bido’s March settlement was paid including the RD$1,074.96 ISR and whether a refund/adjustment is required.

Finding E (2027 ISR scale): noted — please propose the config update ahead of the first 2027 payroll.

Best regards,
…
```

---

## 7. Открытые решения клиента (до/на встрече)

- [ ] Слот 02.10 09:00 DR — кто идёт (Tatiana, Liya, Boris, Gennady, Evgeniy)?
- [ ] Approve список фиксов §5.3
- [ ] **Алисия:** квалификация `INC` / otros fijos (фикс vs incentivo; TSS да/нет; ретро?) — §5a
- [ ] После ответа Алисии: нужен ли labour counsel / что писать Victor по Finding A
- [ ] Возврат ISR Francis 1 074.96
- [ ] Менять ли эталон сверки: Excel → «Odoo после фиксов»

---

## 8. Changelog

### v0.1 — 2026-10-01

- Первый протокол по письму Victor 25.09.2026 и PDF Response Q1–Q10.
- Зафиксированы предлагаемые approve и черновик ответа.
- Finding A: переадресация Алисии (автор Excel), черновик вопроса §5a.
