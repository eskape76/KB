# DEV-2 / DEV-3 — архитектура (payroll blockers)

**Jira:** DEV-2, DEV-3  
**Дата:** 2026-12-09 (Europe/Moscow)  
**Стенд:** `erp.juntoya.com`, модуль `l10n_do_hr_payroll`

---

## Контур

```mermaid
flowchart LR
  subgraph UI["hr.version form (l10n_do_hr_payroll views)"]
    Wage["Wage (enterprise)"]
    SP["schedule_pay (payroll)"]
    LVD["legal_vacation_days (custom)"]
  end
  subgraph Ent["enterprise hr_contract_salary"]
    H["holidays Extra Time Off"]
    WWH["wage_with_holidays"]
  end
  subgraph Calc["Расчёт DO"]
    PD["payment_division ← schedule_pay"]
    Rules["salary rules version.schedule_pay"]
    WD["WORK100 hr_payslip_worked_day"]
  end
  LVD -.->|no link| H
  H -->|holidays≠0| WWH
  SP --> PD
  SP --> Rules
  SP --> WD
```

**Поток после фикса:** оператор видит Wage + `schedule_pay`; легальные дни — в `legal_vacation_days`; enterprise `holidays` остаётся **0** для типового DO-договора → sacrifice не активен. WORK100 и rules читают одну периодичность — `schedule_pay`.

---

## Метаданные / модель

| Объект | Действие | Назначение |
|--------|----------|------------|
| `hr.version.legal_vacation_days` | **создать** | Законные оплачиваемые дни отпуска / год |
| `hr.version.holidays` (кастомное переопределение) | **удалить** из `l10n_do_hr_payroll` | Освободить семантику enterprise sacrifice |
| `hr.version.schedule_form_pay` | **изменить** | Mirror `schedule_pay`, readonly, store |
| `hr.version.schedule_pay` | без изменения определения | Канон периодичности (payroll) |

---

## Слои

| Слой | Ответственность |
|------|-----------------|
| `views/hr_contract_view.xml` | UX: один Pay Schedule; Vacation на `legal_vacation_days` |
| `model/hr_contract.py` | Поля, create/write guard `holidays=0`, mirror `schedule_form_pay` |
| `migrations/.../post-migrate.py` | Одноразовый перенос данных отпуска, обнуление `holidays` |
| `model/hr_payslip_worked_day.py` | DO-специфика WORK100 по `schedule_pay` |
| `data/l10n_do_hr_payroll_salary_rules.xml` | Уже использует `version.schedule_pay` — **без изменений** |
| Enterprise `/usr/lib` | **Вне контура изменений** |

---

## Точки расширения

- Дефолт `legal_vacation_days` (14) — параметр на уровне поля; при необходимости позже — default по structure type через `default` lambda.
- Sacrifice для редких кейсов: enterprise Extra Time Off остаётся доступен стандартным payroll UI (не в кастомном блоке Vacaciones).
- `schedule_form_pay` оставлен как readonly mirror для обратной совместимости RPC/отчётов, читающих старое имя.

---

## Контракты и интеграции

- **RPC/read:** `legal_vacation_days` — публичное поле для UI и будущих отчётов TSS/отпусков.
- **WORK100:** `amount` для non-hourly = f(`contract.wage`, `contract.schedule_pay`, `partial_worked_days`, `number_of_days`) — как сейчас, с заменой источника периодичности.
- **Structure type:** только чтение `default_schedule_pay` при создании договора (стандарт payroll); **inverse запись запрещена** снятием writable related.

---

## Риски и техдолг

| Риск | Влияние | Митигирование |
|------|---------|---------------|
| Старые `wage` с sacrifice | Неверный оклад до ручной правки | Нет mass-update wage; QA п.3 |
| Колонка `holidays` в БД | После миграции 0, дни в `legal_vacation_days` | post-migrate copy + zero |
| Два поля периодичности в API | Путаница интеграций | Mirror readonly; документировать канон `schedule_pay` |
| Enterprise поля sacrifice в форме | Пользователь включит вручную | Приёмка фокус на типовом DO; guard только на create/write кастома |
| Нет depends `hr_contract_salary` | Порядок модулей на VM | Тест на `erp.juntoya.com` после `-u` |

---

# ADR-1: Разведение legal vacation и enterprise salary sacrifice (DEV-2)

**Контекст:** Кастомное `holidays` (default 14, stored) занимает то же имя поля, что enterprise Extra Time Off → sacrifice, скрытие Wage/`schedule_pay`, математика 217/231.

**Варианты:**

1. **A — Новое поле + снять кастомное `holidays`** — чистое разведение; миграция copy→zero. ✓
2. **B — Только default 0** — не восстанавливает UX 14 дней без substitute.
3. **C — Только xpath UI** — Pay Schedule виден, sacrifice остаётся.
4. **D — Отключение sacrifice в кастоме (compute)** — хрупко, дублирует enterprise логику.
5. **E — Шаблоны без 14** — дополнение, не замена A.

**Решение:** **Гибрид A + E + лёгкий guard (элемент D):** поле `legal_vacation_days`, удаление кастомного `holidays`, UI Vacation на новое поле, post-migrate + `create`/`write` выставляют `holidays=0` для записей из кастомного контракта. Шаблоны: default нового поля 14, не писать в `holidays`.

**Отвергнуто:** C alone (симптом UI), B alone (потеря бизнес-UX), полный D (переопределение sacrifice-логики enterprise).

**Последствия:** (+) Wage и Pay Schedule стабильны; (+) семантика отпуска явная. (−) одна миграция БД; (−) внешние скрипты, читавшие кастомное `holidays`, нужно перевести на `legal_vacation_days`.

---

# ADR-2: Единый источник периодичности (DEV-3)

**Контекст:** `schedule_form_pay` = writable related на `structure_type_id.default_schedule_pay` → изменение договора в компании A меняет тип структуры для 8 компаний. WORK100 использует `schedule_form_pay`, rules — `schedule_pay`.

**Варианты:**

1. **1/4 — Унификация на `schedule_pay`, убрать дубль UI, WORK100 на `schedule_pay`** — минимальный diff, один канон. ✓
2. **2 — Stored Selection на версии** — дублирует `schedule_pay` без выгоды.
3. **3 — Один видимый селектор + invisible mirror** — совместимо с 1.
4. **5 — Structure types per company** — вне минимального scope.

**Решение:** **Гибрид 1 + 3:** в UI один селектор — `schedule_pay`; `schedule_form_pay` переопределить как `related='schedule_pay', readonly=True, store=True` (mirror для совместимости); WORK100 читает `schedule_pay` (дублирование логики mirror не требуется в runtime).

**Отвергнуто:** writable related на structure type (текущее состояние); полное удаление поля `schedule_form_pay` без mirror (риск для непросмотренных ссылок в i18n/интеграциях).

**Последствия:** (+) нет кросс-компании записи в structure type; (+) WORK100 = rules. (−) поле `schedule_form_pay` остаётся в модели как техдолг до major-версии модуля.

---

## Решение по вариантам (кратко)

| Задача | Выбор |
|--------|--------|
| DEV-2 | **A + E + guard:** `legal_vacation_days`, убрать кастом `holidays`, migrate, `holidays=0` |
| DEV-3 | **1 + 3:** канон `schedule_pay`, mirror `schedule_form_pay`, WORK100 → `schedule_pay` |

---

## Связанные файлы

- [ТЗ](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-2-3/20261209_182103_DEV-2-3_ARCHITECT-TZ-payroll-blockers.md)
- [Форвард developer](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-2-3/20261209_182103_DEV-2-3_ARCHITECT-FORWARD-DEVELOPER-payroll-blockers.md)
- Код: [hr_contract.py](file:///Users/eskape/Documents/Cursor/JuntoYa/juntoya-odoo/l10n_do_hr_payroll/model/hr_contract.py), [hr_contract_view.xml](file:///Users/eskape/Documents/Cursor/JuntoYa/juntoya-odoo/l10n_do_hr_payroll/views/hr_contract_view.xml), [hr_payslip_worked_day.py](file:///Users/eskape/Documents/Cursor/JuntoYa/juntoya-odoo/l10n_do_hr_payroll/model/hr_payslip_worked_day.py)