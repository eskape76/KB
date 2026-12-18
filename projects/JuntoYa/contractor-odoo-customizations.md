# JuntoYa Odoo — доработки подрядчика (Codeando)

> Снято с ВМ `ssh juntoya-odoo` (100.49.75.27), путь исходников ниже. Дата: 2026-07-14.

## Где лежит код

| Параметр | Значение |
|---|---|
| SSH | `ssh juntoya-odoo` → пользователь **ekarasev** (sudo, без passwordless root) |
| Кастомные addons (ВМ) | `/opt/odoo/custom-addons/juntoya-odoo/` |
| **Локальное зеркало** | [`juntoya-odoo/`](./juntoya-odoo/) — отдельный git, синхронизация: `./juntoya-odoo/sync-from-vm.sh` |
| Git remote подрядчика | `git@github.com:code-luis/juntoya-odoo.git` |
| Ветка на ВМ | `main` @ `e943193` |
| Автор коммитов | **Craulyn Feliz** (9 коммитов, 2026-07-05 … 2026-07-12) |
| Владелец каталога | `codeando:odoo` |
| Odoo conf | `/etc/odoo/odoo.conf` (права `odoo:odoo`, 660 — без sudo не читать) |
| Сервис | `odoo.service` + PostgreSQL 16 |

## История коммитов (кратко)

1. `915c540` — DGII Reports
2. `d75ad82` — LATAM Document Types
3. `9fe38d7` — Popup Message (`sh_message`)
4. `42c3678` / `90690fd` — username suggestions + cleanup
5. `3180ec6` — refactor `hr_payslip` (accounts)
6. `65c696e` — logo config + API
7. `ac4ba93` — MT termination letters
8. `e943193` — **portal сотрудников** + отчёты контракта/справки

---

## Модули (11 в репо)

| Модуль | Статус в БД | Версия | Суть |
|---|---|---|---|
| `l10n_do_hr_payroll` | **installed** | 19.0.1.0.0 | Зарплата ДР: правила TSS/ISR/INFOTEP, loans, events, fiscal obligations, импорты |
| `l10n_do_tss_report` | **installed** | 19.0.0.1 | Автоопределение TSS |
| `l10n_do_accounting` | **installed** | 19.0.1.0.1 | NCF / фискальные последовательности (norma 06-18 DGII) |
| `l10n_do_ecf` | **installed** | 19.0.0.0.1 | Электронные e-CF, сертификаты, acuse recibo API |
| `dgii_reports` | **installed** | 19.0.1.1 | Декларации DGII (606/607/608/IT-1 и т.п.) |
| `l10n_latam_invoice` | **installed** | 19.0.1.0 | Типы LATAM-документов |
| `juntoya_base` | **installed** | 19.0.1.0.0 | Публичный API для Next.js: OTP, register, config, jobs, login guard |
| `juntoya_portal` | **installed** | 19.0.1.0.0 | Портал: payslips, time-off, документы/справки |
| `l10n_do_mt_termination` | **installed** | 19.0.1.0.0 | Письма увольнения для Ministerio de Trabajo |
| `sh_message` | **installed** | 19.0.0.1 | Popup wizard (Softhealer, OPL-1) |
| `l10n_do_hr_payroll_bank` | **uninstalled** | 19.0.0.0.1 | Электронная выплата в банки (BPD, BHD, BDR, BLH, Caribe, Scotiabank) — код есть, модуль не включён |
| `studio_customization` | **installed** | — | Studio (Profalianza Caribe SRL), не в git Codeando |

---

## По доменам

### 1. HR / Payroll (ядро для JuntoYa)

`l10n_do_hr_payroll` — самый большой модуль (~28 py / 38 xml):

- Salary rules & categories (TSS, ISR, INFOTEP, extras…)
- Расширения: `hr.payslip`, `hr.version`, `hr.employee`, loans, personnel actions
- Fiscal obligations (`hr.payroll.fiscal.obligation`)
- Импорты: hours, discounts, employee events / payslip inputs
- Отчёты: payslip, contract, employment certificate, loans, benefits

`l10n_do_tss_report` — wizard/отчёт автоопределения TSS.

`l10n_do_mt_termination` — причины по Código de Trabajo + PDF письмо desahucio/despido/dimisión.

`l10n_do_hr_payroll_bank` — генераторы банковских файлов (не установлен).

### 2. Accounting / DGII / e-CF

- `l10n_do_accounting`: `account.fiscal.sequence`, типы документов, отмена/reversal, layout счетов  
- `dgii_reports`: модель `dgii.reports` + строки покупки/продажи/cancel/exterior/IT1  
- `l10n_do_ecf`: E31–E47, certificates, `ecf.records`; HTTP:
  - `POST/GET /api/v1/acuse_recibo` (public, csrf=False)
  - `POST /api/v1/aprobacion` (заглушка)

### 3. Платформа JuntoYa (мобильное / Next.js)

`juntoya_base` — публичные CORS-endpoints:

| Route | Назначение |
|---|---|
| `GET /juntoya/api/config` | брендинг/аудио/pin-policy (locale es/en/fr/ht) |
| `GET /juntoya/api/config/logo` | логотип |
| `GET /juntoya/api/config/stream` | SSE обновлений конфига |
| `POST /juntoya/api/otp/send`, `/otp/verify` | OTP |
| `POST /juntoya/api/register` | регистрация |
| `GET /juntoya/api/username/suggestions`, `/check` | username |
| `GET /juntoya/api/user/lookup` | lookup |
| `GET /juntoya/api/jobs` | вакансии `hr.job` |
| `GET /juntoya/api/health` | health |
| `GET /juntoya/api/auth/login-check` | lock по телефону |
| `POST /juntoya/api/auth/login-record` | успех/фейл логина |

Модели: `juntoya.config`, `juntoya.otp`, `juntoya.login.guard` + inherit `res.users` / `res.partner`.

### 4. Employee portal

`juntoya_portal` (с 2026-07-12):

- `/my/payslips` — список и деталь расчётного листа  
- `/my/time-off`, `/my/time-off/new` — отпуска  
- `/my/documents` — контракт / certificate  
- лог скачиваний: `hr.document.download.log`

---

## Объём кода (оценка)

~154 Python-файла, ~119 XML (без учёта `__pycache__`). Крупнейшие: payroll, accounting, dgii_reports, e-CF, juntoya_base.

---

## Заметки для нас

1. Исходники читаются без sudo (`rw-rw-r--` под group odoo); `odoo.conf` — нет (660). Чтобы читать conf: `sudo` с паролем или добавить `ekarasev` в группу `odoo`.
2. Банковский модуль лежит на диске, но **не установлен** — если нужна электронная выплата, включить отдельно.
3. Приватный git `code-luis/juntoya-odoo` — для полного аудита лучше получить доступ к remote или клонировать локально.
4. Studio-правки — отдельный слой поверх Codeando.
