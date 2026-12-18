# DEV-2 / DEV-3 — пакет данных для ТЗ (payroll blockers)

**Jira:** [DEV-2](https://drfintech.atlassian.net/browse/DEV-2), [DEV-3](https://drfintech.atlassian.net/browse/DEV-3)  
**Дата:** 2026-12-09 (Europe/Moscow)  
**Источник постановки:** форвард тимлида `20261209_181845_DEV-2-3_TEAMLEAD-FORWARD-ANALYST-payroll-blockers.md`  
**Стенд:** `https://erp.juntoya.com`, БД `odoo19db`  
**Модуль (только кастом):** `l10n_do_hr_payroll` → зеркало `juntoya-odoo/l10n_do_hr_payroll/`

---

## Паспорт стиля Odoo

**Нет.** Отдельного `STYLE-PASSPORT` для Odoo/payroll в `team/experiences/` не найдено. Ориентир: общие правила Экипажа + существующий стиль модуля `l10n_do_hr_payroll`. Правки **не** в enterprise addons под `/usr/lib/...`.

---

## Контекст

Заявки DEV-2 и DEV-3 объединены в микропроект `DEV-2-3/`: два связанных UX/данных блокера на карточке payroll сотрудника (модель `hr.version` в Odoo 19). Корневые причины локализованы тимлидом на стенде и в кастомном коде; задача аналитика — оформить границы, карту полей, критерии приёмки, риски и варианты фикса **без** назначения архитектуры и без правок enterprise.

**Демо-срез (проверено тимлидом, RPC):** компания **JY DEMO PAYROLL SRL** (id **23**), сотрудник **Juan Carlos Pérez Gómez** (id **69**), версия договора id **88**: `holidays=14`, `wage=30000`, `wage_with_holidays=28181.82`, `schedule_pay=semi-monthly`, `schedule_form_pay=semi-monthly`, structure type **Permanent Employee (Salary)** id **1**. Математика salary sacrifice (enterprise `hr_contract_salary`): «раздувание» `wage` при обратном расчёте: `30000×231/217≈31935.48`; обход Гены: `30000×217/231=28181.82` → сохранённый `wage_with_holidays`.

**Multi-company:** structure type id **1** используют версии сотрудников **8 компаний** (~**70** версий) — риск DEV-3 подтверждён.

**Владелец:** чинить **оба** блокера; тест в веб-UI; в Jira не писать до отдельной команды.

---

## Назначение (черновик)

Сделать настройку payroll на карточке сотрудника предсказуемой для ДР: оклад вводится как номинальная сумма, периодичность выплат видна и не ломает другие компании при правке одного договора.

---

## Сводная таблица: симптом → причина → артефакты → приёмка

| ID | Симптом (UI/данные) | Корневая причина | Затронутые модели / views / расчёт | Критерий приёмки (Гена / проверяемо) |
|----|---------------------|------------------|-----------------------------------|--------------------------------------|
| **DEV-2** | На employee Payroll: ввод «оклада» не совпадает с сохранённым `wage`; поле Pay Schedule (`schedule_pay`) пропадает; блок Vacation ведёт себя как salary sacrifice | Кастомное поле `holidays` (default **14**, `store=True`) на `hr.version` **конфликтует по имени** с enterprise `hr_contract_salary.holidays` («Extra Time Off»): при `holidays≠0` enterprise UI скрывает Wage, показывает Wage with Holidays и пересчитывает оклад (231/217). Xpath вставляет `schedule_pay` в ту же зону формы, что скрывается вместе с Wage | `l10n_do_hr_payroll/model/hr_contract.py` (`holidays`, default 14); `views/hr_contract_view.xml` (Vacation, `schedule_pay` после `resource_calendar_id`); enterprise `hr_contract_salary` (не трогаем) | **Дано** открыта карточка payroll сотрудника (emp **69** / аналог). **Когда** вводят Wage и меняют Pay Schedule. **Тогда** Wage и Pay Schedule видны; сохранённый оклад = введённый; дни законного отпуска отображаются в поле, **не участвующем** в salary sacrifice / пересчёте `wage` |
| **DEV-3** | Два поля периодичности (Pay Schedule vs Payment Schedule); правка «Payment Schedule» меняет настройки у других компаний | `schedule_form_pay`: `related='structure_type_id.default_schedule_pay', readonly=False` → запись на договоре **пишет в общий** `hr.payroll.structure.type`. Отдельно `schedule_pay` на версии — источник `payment_division` и большинства salary rules; **исключение:** WORK100 в `hr_payslip_worked_day.py` делит оклад по `schedule_form_pay` | `hr_contract.py` (`schedule_form_pay`, `_compute_payment_division` ← `schedule_pay`); `views/hr_contract_view.xml` (оба поля); `model/hr_payslip_worked_day.py` (WORK100); `data/l10n_do_hr_payroll_salary_rules.xml` (`version.schedule_pay` в правилах) | **Дано** две компании с общим structure type id **1**. **Когда** в одной компании меняют периодичность на договоре/шаблоне. **Тогда** расчёт pay run согласован с **одной** выбранной периодичностью; `default_schedule_pay` у structure type **не** меняется для всей базы из-за правки одного договора |

---

## Термины и карта полей

| Поле / термин | Модель / источник | Роль в продукте | Связь с блокерами |
|---------------|-------------------|-----------------|-------------------|
| `holidays` (кастом) | `hr.version`, `l10n_do_hr_payroll` | «Vacaciones Restantes», UI «Vacaciones / año», **default 14** | **DEV-2:** коллизия с enterprise `holidays` → sacrifice |
| `holidays` (enterprise) | `hr_contract_salary` на `hr.version` | «Extra Time Off», включает salary sacrifice, `wage_with_holidays` | **DEV-2:** ожидает `holidays=0` для «простого» Wage |
| Vacation intent (бизнес) | — | Учёт оплачиваемых законных дней отпуска **без** урезания номинального оклада | Должен быть отделён от sacrifice (DEV-2) |
| `wage` | `hr.version` / payroll | Номинальный оклад в БД | **DEV-2:** искажается при sacrifice + default `holidays=14` |
| `wage_with_holidays` | enterprise | «Видимый» оклад при sacrifice | **DEV-2:** UI/математика 217/231 |
| `schedule_pay` | `hr.version` (payroll) | **Pay Schedule** — периодичность выплат договора | **DEV-3:** канон для `payment_division`; salary rules (`version.schedule_pay`); **DEV-2:** скрывается в UI при `holidays≠0` |
| `schedule_form_pay` | кастом `hr.version` | UI «Forma de Pago» / **Payment Schedule** | **DEV-3:** related writable → `structure_type_id.default_schedule_pay` |
| `default_schedule_pay` | `hr.payroll.structure.type` | Дефолт периодичности типа структуры (общий на все компании с этим type) | **DEV-3:** побочная запись при edit `schedule_form_pay` |
| `payment_division` | compute на `hr.version` | 1 / 2 / 4 от `schedule_pay` (monthly / semi-monthly|bi-weekly / weekly) | **DEV-3:** не использует `schedule_form_pay` |
| `payment_division` (использование) | salary rules, pay run | Делит суммы по периодам | Должна совпадать с фактической периодичностью расчёта WORK100 |

**Расхождение периодичностей (текущий риск):** при расхождении `schedule_pay` и `schedule_form_pay` правила и `payment_division` идут по `schedule_pay`, а сумма WORK100 в worked days — по `schedule_form_pay` → потенциально неверная строка WORK100 в payslip.

---

## Границы

### В scope (фаза DEV-2-3)

- Оба блокера DEV-2 и DEV-3 в модуле **`l10n_do_hr_payroll`** (Python, XML views, при необходимости data defaults в том же модуле).
- Деплой/upgrade модуля на тестовый ERP `erp.juntoya.com` (implicit «чиним оба»).
- Приёмка: веб-UI + согласованность данных на демо-срезе и негатив multi-company для structure type id **1**.

### Вне scope

- Патчи **enterprise** (`hr_contract_salary`, ядро под `/usr/lib/...`).
- Другие локализации и модули вне `l10n_do_hr_payroll`.
- Массовая миграция/пересчёт всех исторических `wage` по базе без явной потребности владельца.
- Перестройка chart of structure types на «по компании» (только как отдельный вариант в списке для архитектора, не обязательный scope).
- Запись комментариев/статусов в Jira.

---

## Исходные данные и источники

| Источник | Что использовано |
|----------|------------------|
| Форвард тимлида | Срез RPC version 88, математика sacrifice, якоря кода, критерии Гены |
| Локальное зеркало | `juntoya-odoo/l10n_do_hr_payroll/model/hr_contract.py`, `views/hr_contract_view.xml`, `model/hr_payslip_worked_day.py`, фрагменты `data/l10n_do_hr_payroll_salary_rules.xml` |
| Jira | Ссылки DEV-2 / DEV-3 (без записи в тикеты) |
| Паспорт стиля | Поиск в `team/experiences/*/STYLE-PASSPORT.md` — Odoo/payroll **нет** |

---

## Допущения

1. На стенде установлен enterprise payroll stack с `hr_contract_salary` (поведение sacrifice подтверждено тимлидом на version 88).
2. `hr.version` — актуальная модель «контракта» в UI Payroll (Odoo 19).
3. Критерий «дни отпуска по закону» = отображение/хранение легальных дней **без** влияния на номинальный `wage` (не обязательно полный модуль отпусков `hr_holidays` в этой фазе).
4. Для приёмки DEV-3 достаточно доказать отсутствие изменения `default_schedule_pay` у structure type при правке одного договора + согласованный расчёт WORK100 с выбранной периодичностью.
5. Шаблоны контрактов с уже сохранёнными `holidays=14` считаются существующими данными (риск, не блокер для ТЗ).

---

## Черновик критериев приёмки

### DEV-2 — веб happy path

1. **Дано** пользователь с правами payroll, компания JY DEMO PAYROLL SRL, сотрудник id **69** (или новый тестовый с тем же structure type). **Когда** открывают Payroll на employee, вводят Wage **30 000** (или другую тестовую сумму), выбирают Pay Schedule **semi-monthly**, сохраняют и переоткрывают. **Тогда** поля Wage и Pay Schedule **видны**; `wage` в данных = **30 000** (± округление UI); нет принудительного режима только «Wage with Holidays» из-за дефолтных 14 дней; поле законных vacation days (как будет названо после фикса) **не** запускает пересчёт `wage` по 217/231.

2. **Дано** новый/чистый договор из шаблона (Load a Template). **Когда** настраивают оклад и Pay Schedule. **Тогда** шаблон не навешивает sacrifice-поведение через default `holidays=14` кастомного поля.

### DEV-2 — данные / регрессия

3. **Дано** version с уже сохранённым «искажённым» `wage` (как 88). **Когда** владелец вручную вводит корректный оклад после фикса. **Тогда** новое значение сохраняется без обратного пересчёта sacrifice (миграция массовая **не** требуется в scope).

### DEV-3 — веб и multi-company

4. **Дано** structure type id **1** с известным `default_schedule_pay` (зафиксировать до теста). **Когда** в компании A на договоре меняют периодичность выплат (то поле, которое останется единственным каноном в UI). **Тогда** `default_schedule_pay` на structure type **не изменился**; договор в компании B с тем же structure type **не** получил другую периодичность в своих полях без явной правки.

5. **Дано** payslip в draft/verify для DO, код WORK100, месячный оклад > 0, выбранная периодичность semi-monthly. **Когда** пересчитывают worked days. **Тогда** сумма WORK100 согласована с **той же** периодичностью, что используется для pay schedule договора (после унификации — одно поле/один источник истины).

6. **Дано** pay run / salary rules, использующие `version.schedule_pay` и `payment_division`. **Когда** периодичность на договоре X. **Тогда** деление в правилах и WORK100 не расходятся (нет сценария «rules monthly, WORK100 semi-monthly» из-за двух полей).

### Негатив

7. **Дано** минимум две компании из восьми, использующих structure type id **1**. **Когда** выполняют тест 4. **Тогда** нет кросс-компании записи в `hr.payroll.structure.type`.

---

## Варианты фикса (для архитектора; без выбора)

### DEV-2 (vacation / wage / UI)

| # | Направление | Суть | Плюсы / минусы |
|---|-------------|------|----------------|
| A | Переименование / новое поле | Вынести «законные дни» в отдельное поле (другое имя), убрать переопределение `holidays` | Чистое разведение с enterprise; нужна правка view + данных default |
| B | Default и семантика | Обнулить default кастомного `holidays` и/или не использовать его в UI; enterprise `holidays` держать 0 | Быстро; риск потери UX «14 дней» без substitute поля |
| C | Views only (частично) | Перенести xpath `schedule_pay` и vacation **вне** блока, скрываемого `hr_contract_salary` при `holidays≠0` | Восстанавливает Pay Schedule; **не** снимает коллизию имён полей |
| D | Явное отключение sacrifice в кастоме | Наследование: compute/onchange/constraint в **кастоме**, чтобы при DOM payroll не применять sacrifice к полю legal vacation (без правки `/usr/lib`) | Сохраняет enterprise модуль; сложнее, нужна аккуратная архитектура |
| E | Шаблоны | Data/view: шаблоны контрактов без `holidays=14` по умолчанию | Снижает боль «Load a Template»; не заменяет A–D |

### DEV-3 (две периодичности)

| # | Направление | Суть | Плюсы / минусы |
|---|-------------|------|----------------|
| 1 | Унификация на `schedule_pay` | Убрать дублирующий UI `schedule_form_pay`; в `hr_payslip_worked_day` WORK100 → `schedule_pay` | Один источник истины; minimal data migration |
| 2 | Stored copy на версии | `schedule_form_pay` → обычное stored поле на `hr.version`, не related на structure type; опционально default из type | Сохраняет label «Forma de Pago»; нужен default при создании |
| 3 | Синхронизация | Один видимый selector; второе поле invisible computed mirror | Меньше путаницы UI; arch решает одностороннюю синхронизацию |
| 4 | Deprecate `schedule_form_pay` | Оставить только `schedule_pay` + i18n label «Payment Schedule» | Простейший UX; проверить отчёты/печать, если ссылались на старое имя |
| 5 | Data (тяжёлый) | Разнести structure types по компаниям | Изолирует дефолты; **вне** минимального scope, только если 1–4 недостаточно |

**Связка:** варианты DEV-3 **1/4** требуют правки WORK100; удалять `schedule_form_pay` «в ноль» без замены в worked_day **нельзя** (подтверждено кодом).

---

## Риски

| Риск | Описание | Митигация (на уровне требований) |
|------|----------|----------------------------------|
| Сохранённые wage | Версии с `holidays=14` и пересчитанным `wage` / `wage_with_holidays` | Ручная коррекция при следующем редактировании; без массового скрипта в фазе |
| Шаблоны | Contract templates с default 14 в кастомном поле | Проверка Load a Template в QA; при необходимости data default в модуле |
| Multi-company structure type | ~70 версий / 8 компаний на type id **1** | Негативный тест DEV-3; запрет inverse на shared type |
| Расхождение WORK100 vs rules | Два поля периодичности | Унификация — явный критерий приёмки п. 5–6 |
| Зависимости manifest | `l10n_do_hr_payroll` не объявляет `hr_contract_salary` в `depends`, но поведение на стенде есть | Архитектор: учесть порядок наследования/модулей на VM при проектировании view fixes |
| Логирование WORK100 | `hr_payslip_worked_day.py` — verbose `_logger.info` в compute | Не блокер; code review может предложить убрать шум отдельно |

---

## Открытые вопросы владельцу

**Нет.** Границы и критерии Гены зафиксированы в форварде тимлида; неоднозначностей, без которых нельзя принять ТЗ, не выявлено.

---

## Передаю архитектору для ТЗ с фокусом на …

Разведение кастомного учёта законных vacation days и enterprise salary sacrifice (поле `holidays`, xpath UI, default 14) **и** единый источник периодичности выплат без записи в общий `hr.payroll.structure.type` (связка `schedule_pay` / `schedule_form_pay` / WORK100), только в `l10n_do_hr_payroll`.

---

## Критерии готовности пакета аналитика (чеклист тимлида)

- [x] Одна таблица: симптом → корневая причина → затронутые модели/views → критерий приёмки (DEV-2 и DEV-3)
- [x] Карта полей: `holidays` / vacation intent / `wage` / `wage_with_holidays` / `schedule_pay` / `schedule_form_pay` / `default_schedule_pay` / `payment_division`
- [x] Границы: scope / out of scope
- [x] Черновик приёмки веб: happy-path emp 69 + негатив multi-company structure type
- [x] Варианты фикса списком для архитектора (без выбора)
- [x] Риски
- [x] Вопросы владельцу — нет
- [x] Паспорт стиля Odoo — **нет**

---

## Связанные файлы

- [Форвард тимлида → analyst](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-2-3/20261209_181845_DEV-2-3_TEAMLEAD-FORWARD-ANALYST-payroll-blockers.md)
- [hr_contract.py (кастом)](file:///Users/eskape/Documents/Cursor/JuntoYa/juntoya-odoo/l10n_do_hr_payroll/model/hr_contract.py)
- [hr_contract_view.xml](file:///Users/eskape/Documents/Cursor/JuntoYa/juntoya-odoo/l10n_do_hr_payroll/views/hr_contract_view.xml)
- [hr_payslip_worked_day.py](file:///Users/eskape/Documents/Cursor/JuntoYa/juntoya-odoo/l10n_do_hr_payroll/model/hr_payslip_worked_day.py)