# DEV-2 / DEV-3 — ТЗ (payroll blockers)

**Jira:** [DEV-2](https://drfintech.atlassian.net/browse/DEV-2), [DEV-3](https://drfintech.atlassian.net/browse/DEV-3)  
**Дата:** 2026-12-09 (Europe/Moscow)  
**Архитектор:** crew/architect  
**Модуль:** только `l10n_do_hr_payroll` (зеркало: `juntoya-odoo/l10n_do_hr_payroll/`)  
**Паспорт стиля Odoo:** нет — ориентир: стиль существующего модуля + артефакты Экипажа.

---

## Назначение

Устранить два связанных блокера на карточке payroll (`hr.version`): (1) коллизия кастомного `holidays` с enterprise salary sacrifice → скрытие Wage / Pay Schedule и искажение `wage`; (2) двойная периодичность (`schedule_pay` vs writable related `schedule_form_pay`) → запись в общий `hr.payroll.structure.type` и расхождение WORK100 с salary rules.

Целевая аудитория: payroll-операторы ДР (Гена), мультикомпания на общем structure type id **1** (~70 версий / 8 компаний).

---

## Термины

| Термин | Определение |
|--------|-------------|
| `legal_vacation_days` | Новое кастомное поле: оплачиваемые **законные** дни отпуска в год (UX «Vacaciones / año»), **без** salary sacrifice |
| `holidays` (enterprise) | Поле `hr_contract_salary`: Extra Time Off; при `≠ 0` включает sacrifice, `wage_with_holidays`, скрывает номинальный Wage |
| `schedule_pay` | Периодичность договора (payroll); **единый канон** после фикса |
| `schedule_form_pay` | Legacy UI «Forma de Pago»; после фикса — readonly mirror `schedule_pay`, не пишет в structure type |
| `payment_division` | Compute от `schedule_pay` (1 / 2 / 4) |

---

## Функциональные требования

### DEV-2 — отпуск и оклад

- **ФТ-2.1:** Ввести stored-поле `legal_vacation_days` (`Float`, default **14**, help как у текущих «Vacaciones legales») на `hr.version` в `model/hr_contract.py`.
- **ФТ-2.2:** **Удалить** переопределение поля `holidays` в кастомном модуле (не хранить «14 дней отпуска» в enterprise-колонке `holidays`).
- **ФТ-2.3:** UI «Vacaciones / año» в `views/hr_contract_view.xml` привязать к `legal_vacation_days` (label `for="legal_vacation_days"`).
- **ФТ-2.4:** При создании и записи версии в рамках модуля: **принудительно** держать enterprise `holidays = 0` (write/create в `hr.version` inherit), чтобы sacrifice не активировался из данных модуля. Не блокировать осознанное использование sacrifice через другие точки UI enterprise, если пользователь явно выставит Extra Time Off вне кастомного блока (допустимо оставить enterprise-поля нетронутыми в XML, если sacrifice не триггерится default’ом).
- **ФТ-2.5:** Поля **Wage** и **Pay Schedule** (`schedule_pay`) остаются видимыми при типичной настройке DO (emp **69**, новый договор из шаблона).
- **ФТ-2.6:** Сохранённый `wage` при вводе оператором = введённая сумма (без обратного пересчёта 217/231 из-за default 14 в `holidays`).

### DEV-3 — периодичность

- **ФТ-3.1:** **Единый источник истины** для расчёта и UI: `schedule_pay`.
- **ФТ-3.2:** Убрать с формы дублирующий селектор `schedule_form_pay` (видимое поле после `structure_type_id`).
- **ФТ-3.3:** Переопределить `schedule_form_pay`: `related='schedule_pay'`, `store=True`, `readonly=True` (non-writable mirror); **не** `related='structure_type_id.default_schedule_pay'`, `required` снять.
- **ФТ-3.4:** В `model/hr_payslip_worked_day.py` ветки WORK100 (semi-monthly / bi-weekly / monthly) перевести на **`contract.schedule_pay`**.
- **ФТ-3.5:** Правка периодичности на договоре/шаблоне **одной** компании **не** изменяет `hr.payroll.structure.type.default_schedule_pay` для structure type id **1** (и любых общих типов).

### Миграция данных (минимальная)

- **ФТ-M.1:** При `-u l10n_do_hr_payroll`: для всех `hr.version`, где кастом ранее писал в `holidays` значение `> 0`, скопировать значение в `legal_vacation_days` (если новое поле пусто/0), затем установить `holidays = 0`.
- **ФТ-M.2:** **Не** выполнять массовый пересчёт `wage` / `wage_with_holidays` по базе.
- **ФТ-M.3:** Бамп версии модуля в `__manifest__.py` (например `19.0.1.0.1`) + скрипт в `migrations/19.0.1.0.1/post-migrate.py` (или `pre-migrate.py` по соглашению Odoo в репозитории).

---

## Нефункциональные требования

- **НФТ-1:** Правки только в `l10n_do_hr_payroll`; **запрет** изменений под `/usr/lib/...` (enterprise addons).
- **НФТ-2:** Совместимость Odoo **19**, модель `hr.version`, установленный на стенде `hr_contract_salary` (поведение учтено, патч не делаем).
- **НФТ-3:** Upgrade модуля на `erp.juntoya.com` без простоя критичных payroll-процессов (стандартный `-u`).
- **НФТ-4:** Обновить `i18n/es_DO.po` для `legal_vacation_days` (и при необходимости снять устаревшие подписи `schedule_form_pay` в UI).

---

## Ограничения и допущения

- Исторические «искажённые» `wage` (version **88**) корректируются вручную при следующем редактировании.
- Полный учёт отпусков в `hr_holidays` — вне фазы; нужен только UX + хранение легальных дней.
- `depends` в manifest **не** обязан включать `hr_contract_salary`; порядок загрузки на VM уже даёт enterprise-поля.
- Verbose `_logger.info` в WORK100 — не блокер; вынос в отдельную задачу по желанию code review.

---

## Критерии приёмки (QA)

Скопированы из пакета аналитика с уточнениями под выбранную архитектуру.

### DEV-2 — веб

1. **Дано** payroll-права, компания JY DEMO PAYROLL SRL (23), сотрудник **69** (или новый с тем же structure type). **Когда** вводят Wage **30 000**, Pay Schedule **semi-monthly**, сохраняют и переоткрывают. **Тогда** Wage и Pay Schedule **видны**; `wage` = **30 000** (± округление UI); нет режима только «Wage with Holidays» из-за default отпуска; **Vacaciones** редактирует `legal_vacation_days`, **не** пересчитывает `wage` по 217/231.

2. **Дано** новый договор **Load a Template**. **Когда** настраивают оклад и Pay Schedule. **Тогда** sacrifice не включается из default кастомного поля; `holidays` в данных **0** (или не активирует sacrifice).

### DEV-2 — данные

3. **Дано** version **88** с историческим `wage`. **Когда** вручную вводят корректный оклад после фикса. **Тогда** значение сохраняется без sacrifice-пересчёта; массовая миграция wage **не** выполнялась.

### DEV-3 — веб и multi-company

4. **Дано** structure type **1**, зафиксированный `default_schedule_pay` до теста. **Когда** в компании A меняют **Pay Schedule** на договоре. **Тогда** `default_schedule_pay` structure type **не изменился**; договор компании B **без** неявной смены периодичности.

5. **Дано** payslip DO, WORK100, оклад > 0, **semi-monthly** на договоре. **Когда** пересчитывают worked days. **Тогда** сумма WORK100 согласована с `schedule_pay` (для monthly оклада quincenal: `wage / 2` при semi-monthly).

6. **Дано** salary rules с `version.schedule_pay` и `payment_division`. **Когда** периодичность на договоре X. **Тогда** rules и WORK100 **не расходятся**.

### Негатив

7. **Дано** ≥2 компании на structure type **1**. **Когда** тест 4. **Тогда** нет кросс-компании записи в `hr.payroll.structure.type`.

---

## Перечень файлов для разработчика

| Файл | Действие |
|------|----------|
| `juntoya-odoo/l10n_do_hr_payroll/__manifest__.py` | bump `version` |
| `juntoya-odoo/l10n_do_hr_payroll/migrations/19.0.1.0.1/post-migrate.py` | **создать** — миграция `holidays` → `legal_vacation_days`, `holidays=0` |
| `juntoya-odoo/l10n_do_hr_payroll/model/hr_contract.py` | поля `legal_vacation_days`; удалить `holidays`; переопределить `schedule_form_pay`; `create`/`write` для `holidays=0` |
| `juntoya-odoo/l10n_do_hr_payroll/views/hr_contract_view.xml` | Vacation → `legal_vacation_days`; убрать видимый `schedule_form_pay`; оставить `schedule_pay` |
| `juntoya-odoo/l10n_do_hr_payroll/model/hr_payslip_worked_day.py` | WORK100 → `schedule_pay` |
| `juntoya-odoo/l10n_do_hr_payroll/i18n/es_DO.po` | перевод нового поля |

**Не трогать:** `/usr/lib/...`, enterprise `hr_contract_salary` исходники, другие модули.

**Опционально (не обязательно для закрытия DEV-3):** `model/hr_payslip.py` ~819 — для DO опираться только на `schedule_pay` в проверке длительности payslip.

---

## Открытые вопросы

- Нет (пакет аналитика закрыт).

---

## Связанные артефакты

- [Архитектура и ADR](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-2-3/20261209_182103_DEV-2-3_ARCHITECT-ARCHITECTURE-payroll-blockers.md)
- [Форвард developer](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-2-3/20261209_182103_DEV-2-3_ARCHITECT-FORWARD-DEVELOPER-payroll-blockers.md)
- [Пакет analyst](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-2-3/20261209_181933_DEV-2-3_ANALYST-PACKAGE-payroll-blockers.md)