# JuntoYa — Odoo API. База знаний

> Собрано в ходе исследования инстанса. Дата: 2026-07-07.

> См. также: [dgii-rnc-knowledge-base.md](./dgii-rnc-knowledge-base.md) — поиск организаций по RNC (DGII).  
> См. также: [вопросы-к-разработчику.md](./вопросы-к-разработчику.md) — сущность KB; вопросы по зарплате: [Payroll/вопросы-к-разработчику.md](./Payroll/вопросы-к-разработчику.md).

## 1. Доступ и подключение

### Текущий контур (тестовый ERP)

| Параметр | Значение |
|---|---|
| Веб-интерфейс | `https://erp.juntoya.com/odoo` |
| **База API (root)** | `https://erp.juntoya.com` (без `/odoo`) |
| Версия Odoo | **19.0+e** (Enterprise) |
| Имя базы данных (db) | `odoo19db` |
| Логин | `admin` |
| UID | `6` |
| Пользователь | Admin |
| Компания | Sunpire SRL (id=1) |
| Пароль | переменная окружения `$ODOO_PASSWORD` |
| **SSH на ВМ** | `ssh juntoya-odoo` → `ekarasev@100.49.75.27`, ключ `~/.ssh/id_ed25519_juntoya` |
| Custom addons | `/opt/odoo/custom-addons/juntoya-odoo/` (Codeando) — см. [contractor-odoo-customizations.md](./contractor-odoo-customizations.md) |

> **Важно:** API работает на корневом домене, НЕ на `/odoo/...`.
> Запросы к `https://erp.juntoya.com/odoo/xmlrpc/...` возвращают `400 Session expired (invalid CSRF token)`.

### Эндпоинты API

- `https://erp.juntoya.com/xmlrpc/2/common` — версия, аутентификация
- `https://erp.juntoya.com/xmlrpc/2/object` — работа с моделями
- `https://erp.juntoya.com/jsonrpc` — JSON-RPC (универсальный)

### Переменные окружения

```bash
export ODOO_URL=https://erp.juntoya.com
export ODOO_DB=odoo19db
export ODOO_LOGIN=admin
export ODOO_PASSWORD='...'   # только локально, не в git
```

Шаблон — `.env.example`, локальные значения — `.env` (в `.gitignore`).

### Ограничения

- `db.list` через XML-RPC недоступен (`Method not found`).
- Имя базы видно на `/web/database/selector` → `odoo19db`.
- Права доступа ограничены группами безопасности пользователя.

### Предыдущий контур (sandbox CloudPepper, архив)

| Параметр | Значение |
|---|---|
| Веб-интерфейс | `https://juntoya.codeando.cloud/odoo` |
| База API | `https://juntoya.codeando.cloud` |
| db | `ci9o7lyd9x.cloudpepper.site` |
| Логин | `evgeniy.karasev@juntoya.com` |

> Разделы 3+ ниже исследованы на sandbox CloudPepper — на `erp.juntoya.com` данные могут отличаться.

---

## 2. Нюансы Odoo 19 API (важно!)

1. **Пустой домен** в `search_read` / `search_count` передаётся как **пустой список args** `[]`,
   а НЕ `[[]]`. Вариант `[[]]` вызывает `ValueError: Domain() invalid item in domain: []`.

2. `search_count` **требует** позиционный аргумент `domain` (нельзя вызывать без него).

3. `search_read`: домен и поля лучше передавать через `kw` (`domain`, `fields`, `limit`, `order`),
   чтобы избежать ошибки `search_read() got multiple values for argument 'fields'`.

4. `fields_get` с фильтром атрибутов может вернуть неполные словари — некоторые ключи (`type`, `string`)
   могут отсутствовать; обрабатывать через `.get()`.

### Шаблон вызова (Python, JSON-RPC)

```python
import json, os, urllib.request

URL = "https://erp.juntoya.com/jsonrpc"
DB  = "odoo19db"
UID = ...  # common.authenticate(...)
PWD = os.environ["ODOO_PASSWORD"]

def rpc(model, method, args=None, kw=None):
    body = {
        "jsonrpc": "2.0", "method": "call", "id": 1,
        "params": {
            "service": "object", "method": "execute_kw",
            "args": [DB, UID, PWD, model, method, args or [], kw or {}]
        }
    }
    req = urllib.request.Request(URL, data=json.dumps(body).encode(),
                                 headers={"Content-Type": "application/json"})
    resp = json.loads(urllib.request.urlopen(req).read())
    if "error" in resp:
        raise SystemExit(json.dumps(resp["error"], indent=2, ensure_ascii=False))
    return resp["result"]

# пример: пустой домен = []
rules = rpc("hr.salary.rule", "search_read",
            kw={"fields": ["name", "code"], "limit": 10})
```

### Шаблон вызова (Python, XML-RPC)

```python
import os, xmlrpc.client

from odoo_config import ODOO_URL, ODOO_DB, ODOO_LOGIN, ODOO_PASSWORD

common = xmlrpc.client.ServerProxy(f"{ODOO_URL}/xmlrpc/2/common")
uid    = common.authenticate(ODOO_DB, ODOO_LOGIN, ODOO_PASSWORD, {})
models = xmlrpc.client.ServerProxy(f"{ODOO_URL}/xmlrpc/2/object")
```

---

## 3. Модель сотрудника (HR)

В Odoo 19 «контракт» — это **не** `hr.contract`, а модель **`hr.version`** («Employee Contract» / версия сотрудника).
При создании `hr.employee` контракт (`hr.version`) создаётся автоматически.

```
hr.employee
  ├── resource_id      → resource.resource (создаётся автоматически)
  └── version_ids      → hr.version (контракт, создаётся автоматически)
        ├── date_version        *обязательно*
        ├── employee_type       *обязательно*
        ├── wage / contract_wage
        ├── structure_type_id   (тип зарплаты)
        ├── resource_calendar_id (график)
        └── contract_type_id    (Permanent / Temporary / ...)
```

Поля `wage`, `structure_type_id`, `resource_calendar_id`, `date_version` на `hr.employee` —
**related** от текущего контракта (`version_id`), их можно передать сразу при `create`.

### Комментарии в карточке

- `additional_note` (text) — поле «Additional Note», хранится в `hr.version`, доступно на `hr.employee`.
- `message_ids` — Chatter (лента), пишется через `message_post`.

### Минимум для создания employee

Достаточно только `name` — остальное подставится из дефолтов (`default_get`):

| Поле | Дефолт |
|---|---|
| `company_id` | 1 (Gente YA) |
| `employee_type` | `employee` |
| `date_version` | сегодня |
| `structure_type_id` | 1 (Empleado Fijo) |
| `resource_calendar_id` | 1 (Standard 40h/week) |

### Рекомендуемый payload (с зарплатой)

```json
{
  "name": "Nombre Apellido",
  "work_email": "correo@juntoya.com",
  "work_phone": "8090000000",
  "company_id": 1,
  "department_id": 1,
  "job_id": 1,
  "employee_type": "employee",
  "date_version": "2026-06-23",
  "wage": 75000.0,
  "wage_type": "monthly",
  "structure_type_id": 1,
  "resource_calendar_id": 1,
  "contract_type_id": 1
}
```

`employee_type`: `employee`, `worker`, `student`, `trainee`, `contractor`, `freelance`

---

## 4. Справочники (актуальные ID)

| Сущность | Модель | ID | Значение |
|---|---|---|---|
| Компания | `res.company` | 1 | Gente YA |
| | | 3 | IKARO MARMOL Y GRANITO SRL. |
| | | **6** | **CONSTRUCTORA DOMCONST SRL** (RNC 131636357) |
| Отдел | `hr.department` | 1 | Administration |
| Должность | `hr.job` | 1 | Gerente de Sistemas |
| Тип контракта | `hr.contract.type` | 1 | Permanent |
| | | 2 | Temporary |
| | | 5 | Full-Time |
| | | 6 | Part-Time |
| Тип зарплаты | `hr.payroll.structure.type` | 1 | Empleado Fijo (Salario) — monthly |
| | | 2 | Worker — monthly |
| | | 26 | Empleado Extranjero (Salario) |
| | | 27 | Empleado Fijo (Horas) — hourly |
| График | `resource.calendar` | 1 | Standard 40 hours/week |
| | | 11 | Standard 44h + Sabados |

`hr.payroll.structure.type` id=1 → default структура **id=32** (Nómina de Empleados Internos).

---

## 5. Payroll (расчёт зарплаты)

Два уровня:
1. **`hr.salary.rule`** — правила расчёта (считаются автоматически в payslip).
2. **`hr.payslip.input.type`** — виды ручного ввода (часы, бонусы, удержания).

### Структуры зарплаты (`hr.payroll.structure`)

| ID | Название | Правил |
|---|---|---|
| 1 | Regular Pay | 8 |
| 2 | Worker Pay | 8 |
| **32** | **Nómina de Empleados Internos** (default для fijo) | **47** |
| 33 | Nómina de Empleados Salida | 3 |
| 34 | Doble sueldo | 0 |
| 35 | Empleados extranjeros | 0 |

### Категории правил (`hr.salary.rule.category`, 29 шт.)

| Код | Название | Смысл |
|---|---|---|
| BASE | Básico | Базовая зарплата |
| SALARIO | Salario Ordinario | Обычная зарплата |
| OREM | Otras Remuneraciones | Прочие начисления |
| INEX | Ingresos Exentos | Необлагаемые доходы |
| BRUTO | Bruto | Брутто |
| COT | Salarios Cotizables | Облагаемая база (TSS/DGII/INFOTEP) |
| TSSE | Retenciones - TSS | Удержания TSS (сотрудник) |
| ISRE | Retenciones - ISR | Удержание подоходного налога |
| INFE | Retenciones - INFOTEP | Удержание INFOTEP |
| DDS | Deducciones del Salario | Удержания из зарплаты |
| ODED | Otras Deducciones | Прочие удержания |
| PRE | Préstamos | Займы/кооператив |
| COMP | Contribución De La Compañía | Взносы работодателя |
| NET | Neto | Нетто |

### Начисления — структура «Nómina de Empleados Internos» (id=32), 28 правил

| Seq | Код | Название | Категория |
|---|---|---|---|
| 1 | BASIC | Salario básico | Básico |
| 2 | APAGAR | Salario a Pagar | Salario Ordinario |
| 5 | DIETA | Dieta | Otras Remuneraciones |
| 11 | COM | Comisiones | Salario Ordinario |
| 12 | INC | Incentivos | Otras Remuneraciones |
| 13 | BVAC | Bono Vacacional | Otras Remuneraciones |
| 13 | PVAC | Vacaciones Pagadas | Salario Ordinario |
| 13 | VAC | Vacaciones | Salario Ordinario |
| 14 | HEL | Horas Extra Laborables (35%) | Otras Remuneraciones |
| 15 | HEF | Horas Extra Feriadas (100%) | Otras Remuneraciones |
| 15 | HLT | Horas Libre | Otras Remuneraciones |
| 15 | PROPIL | Propina Legal | Otras Remuneraciones |
| 16 | HEN | Horas Extra Nocturnas (50%) | Otras Remuneraciones |
| 16 | HNI | Horas Nocturnas (15%) | Salario Ordinario |
| 17 | BONOS | Bonificación | Otras Remuneraciones |
| 92 | REPA | Regalía Pascual | Ingresos Exentos |
| 98 | COMB | Combustible | Otras Remuneraciones |
| 98 | UVEH | Uso de Vehiculo | Otras Remuneraciones |
| 99 | ALM | Almuerzo | Otras Remuneraciones |
| 100 | GROSS | Salario Bruto | Bruto |
| 101 | COTSS | Salario Cotizable - TSS | Salarios Cotizables |
| 150 | COTDGII | Salario Cotizable - DGII | Salarios Cotizables |
| 190 | COTINF | Salario Cotizable - INFOTEP | Salarios Cotizables |
| 350 | INEX | Ingresos Exentos | Ingresos Exentos |
| 351 | REEM | Reembolsos | Ingresos Exentos |
| 400 | ISRCRED | Saldo a Favor del ISR | Ingresos Exentos |
| 498 | OINGR | Otros Ingreso Esp. | Otras Ingresos Esp. |

### Удержания — структура id=32, 18 правил

| Seq | Код | Название | Категория | На payslip |
|---|---|---|---|---|
| 1 | NLAB | Ausencias | Deducciones del Salario | да |
| 130 | SFSE | Retención - Seguro Familiar de Salud (ARS/SFS) | Retenciones - TSS | да |
| 131 | SVDSE | Retención - Fondo de Pensiones (AFP/SVDS) | Retenciones - TSS | да |
| 132 | SFSC | Contribución - Seguro Familiar de Salud (SFS) | Contribución Compañía | нет |
| 133 | SVDSC | Contribución - Fondo de Pensiones (AFP/SVDS) | Contribución Compañía | нет |
| 134 | SRLC | Contribución - Seguro de Riesgos Laborales (SRL) | Contribución Compañía | нет |
| 145 | DEPA | Dependientes Adicionales | Retenciones - TSS | да |
| 180 | ISR | Retención - Impuesto sobre la Renta (ISR) | Retenciones - ISR | да |
| 210 | INFE | Retención - INFOTEP (Bonificación) | Retenciones - INFOTEP | да |
| 340 | INFC | Contribución - INFOTEP | Contribución Compañía | нет |
| 440 | SEV | Seguro de Vida | Otras Deducciones | да |
| 450 | PRE | Acuerdo de Pago | Préstamos | да |
| 451 | COOA | Cooperativa - Ahorro | Préstamos | да |
| 451 | COOP | Cooperativa - Préstamo | Préstamos | да |
| 460 | UNIF | Uniformes | Otras Deducciones | да |
| 470 | CAJA | Faltante en Caja | Otras Deducciones | да |
| 490 | DDSL | Otras Deducciones | Otras Deducciones | да |
| 493 | SEC | Seguro Complementario | Otras Deducciones | да |

**Итог:** `NET` (Salario Neto), seq=500.

### Ручной ввод (`hr.payslip.input.type`) для структуры id=32

| Код | Название | Тип |
|---|---|---|
| DLAB | Días Laborados | ввод |
| REAL | Salario Real (Ej: Ingreso mitad mes) | корректировка |
| DIETAE | Dieta de Empleado | начисление |
| INC | Incentivo | начисление |
| COMV | Comisiones por Venta | начисление |
| COMC | Comisiones por Cobro | начисление |
| PROPIL | Propina Legal | начисление |
| VAC | ¿Pagar de Vacaciones? (1, si aplica) | начисление |
| PVAC | Dias Vacaciones Pagadas | начисление |
| BVAC | Bono Vacacional | начисление |
| HEL | Horas Extra (35%) | начисление |
| HEF | Horas Feriadas (100%) | начисление |
| HEN | Horas Extra Nocturnas (50%) | начисление |
| HNI | Horas Nocturnas (15%) | начисление |
| BONO | Bonificaciones | начисление |
| REPA | Regalía Pascual | начисление |
| REEM | Reembolso por Gasto | начисление |
| INEX | Otros Ingresos Exentos | начисление |
| ISRCRED | ISR a Favor | начисление |
| COMB | Combustible | начисление |
| UVEH | Uso de Vehiculo | начисление |
| ALM | Almuerzo | начисление |
| NLAB | Ausencias | удержание |
| CAJA | Faltante en Caja | удержание |
| DDSL | Otras Deducciones | удержание |
| UNIF | Uniformes | удержание |
| SEC | Seguro Complementario | удержание |
| SEV | Seguro de Vida | удержание |
| PRE | Acuerdo de Pago | удержание |
| COOP | Cooperativa – Préstamo | удержание |
| COOA | Cooperativa - Ahorro | удержание |

### Логика расчёта (без доп. вводов, оклад 75 000 DOP)

1. **BASIC** → базовая зарплата
2. **APAGAR** → к выплате
3. **GROSS** → брутто
4. **COTSS / COTDGII / COTINF** → облагаемые базы
5. **SFSE, SVDSE, ISR** → удержания TSS + подоходный налог
6. **NET** → нетто

Доп. начисления/удержания добавляются через payslip inputs (коды из таблицы выше).

---

## 6. Полезные модели

| Модель | Назначение |
|---|---|
| `hr.employee` | Сотрудники |
| `hr.version` | Контракт / версия сотрудника |
| `hr.department` | Отделы |
| `hr.job` | Должности |
| `hr.contract.type` | Типы контрактов |
| `hr.payslip` | Расчётный лист |
| `hr.payslip.run` | Пакетный расчёт (Pay Run) |
| `hr.payslip.line` | Строки расчётного листа |
| `hr.payslip.input` | Ручные входы в расчёт |
| `hr.payslip.input.type` | Виды ручного ввода |
| `hr.salary.rule` | Правила расчёта |
| `hr.salary.rule.category` | Категории правил |
| `hr.payroll.structure` | Структуры зарплаты |
| `hr.payroll.structure.type` | Типы структур |
| `hr.leave` | Отпуска |
| `hr.attendance` | Посещаемость |
| `hr.applicant` | Кандидаты (рекрутинг) |

---

## 7. Тестовые данные

Создан тестовый сотрудник через API:

| Поле | Значение |
|---|---|
| Employee ID | 9 |
| Contract ID (hr.version) | 9 |
| Имя | Carlos Alberto Méndez Reyes |
| Email | carlos.mendez.reyes@juntoya.com |
| Телефон | 8095551234 |
| Отдел | Administration |
| Должность | Gerente de Sistemas |
| Зарплата | 75 000 / monthly |
| Тип контракта | Permanent |
| Структура | Nómina de Empleados Internos (id=32) |
| Additional Note | `Evgeniy.Karasev - test` |

Существующие сотрудники: id=1 Administrator, id=5 Victor Perez.

> В базе есть «сиротские» контракты `hr.version` (id 2,3,4) без `employee_id` — черновики из UI.

---

## 8. CONSTRUCTORA DOMCONST SRL (company_id=6)

Создана 2026-07-09. Источник данных: DGII RNC 131636357.

| Поле | Значение |
|---|---|
| Company ID | **6** |
| Partner ID | 36 |
| RNC (vat) | `131636357` |
| Razón Social | CONSTRUCTORA DOMCONST SRL |
| Ciudad | Puerto Plata |
| Provincia | Puerto Plata (state_id=1106) |
| País | Dominican Republic (country_id=61) |
| Moneda | DOP (currency_id=74) |
| Email | constructora@domconst.com |
| Teléfono | +1 809 448-3777 |
| Website | https://domconst.com |
| DGII start date | 2017-06-29 |
| e-CF issuer | sí |
| Tax payer type | taxpayer |
| Partner type | legal_entity |
| Estado DGII | ACTIVO |

### HR-справочники для новых сотрудников

| Сущность | ID | Значение |
|---|---|---|
| Отдел | 4 | Administration |
| График | 8 | Standard 40 hours/week |
| Тип зарплаты | 1 | Empleado Fijo (Salario) — monthly |
| Структура payroll | 32 | Nómina de Empleados Internos |
| Тип контракта | 1 | Permanent |

### Создание компании через API (нюанс)

При `res.company` create с `country_id=61` Odoo пытается загрузить chart of accounts (`do`) и падает с ошибкой `Missing required value for Tax Name`. Обход: создать компанию **без country** (только `name`, `vat`, `currency_id`), затем `write` остальные поля включая `country_id`.

```python
company_id = rpc("res.company", "create", [{
    "name": "CONSTRUCTORA DOMCONST SRL",
    "vat": "131636357",
    "currency_id": 74,
}])
rpc("res.company", "write", [[company_id], {
    "city": "Puerto Plata",
    "state_id": 1106,
    "country_id": 61,
    # ...
}])
```
