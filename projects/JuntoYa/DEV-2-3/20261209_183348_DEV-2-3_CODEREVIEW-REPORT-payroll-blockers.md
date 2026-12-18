# DEV-2 / DEV-3 — CODEREVIEW REPORT — `l10n_do_hr_payroll` payroll blockers

**Дата:** 2026-12-09 18:33:48 (Europe/Moscow)  
**Роль:** codereview  
**Jira:** [DEV-2](https://drfintech.atlassian.net/browse/DEV-2), [DEV-3](https://drfintech.atlassian.net/browse/DEV-3)  
**Модуль:** `juntoya-odoo/l10n_do_hr_payroll/`  
**Резолюция:** **передаю QA** (после admin restart + `-u` на стенде)

---

## Входные материалы

- [ARCHITECT-TZ](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-2-3/20261209_182103_DEV-2-3_ARCHITECT-TZ-payroll-blockers.md)
- [ARCHITECTURE / ADR](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-2-3/20261209_182103_DEV-2-3_ARCHITECT-ARCHITECTURE-payroll-blockers.md)
- [DEVELOPER-FORWARD-CODEREVIEW](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-2-3/20261209_183241_DEV-2-3_DEVELOPER-FORWARD-CODEREVIEW-payroll-blockers.md)
- [DEVELOPER-SUMMARY](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-2-3/20261209_183241_DEV-2-3_DEVELOPER-SUMMARY-payroll-blockers.md)
- Diff vs baseline `d8f214d` (зеркало VM): 6 файлов из summary

---

## Соответствие ТЗ и архитектуре

| Требование | Статус | Комментарий |
|------------|--------|-------------|
| ФТ-2.1 `legal_vacation_days` (Float, default 14, stored) | ✓ | `model/hr_contract.py` |
| ФТ-2.2 Удалить кастомное переопределение `holidays` | ✓ | Поле `holidays` с default 14 убрано из кастома |
| ФТ-2.3 UI Vacaciones → `legal_vacation_days` | ✓ | `for="legal_vacation_days"`, label Vacaciones |
| ФТ-2.4 `create`/`write` → `holidays=0` | ✓ | См. замечание major по enterprise Extra Time Off |
| ФТ-3.1–3.3 Канон `schedule_pay`, mirror `schedule_form_pay` | ✓ | Writable related на structure type снят; дубль UI убран |
| ФТ-3.4 WORK100 → `schedule_pay` | ✓ | `hr_payslip_worked_day.py` |
| ФТ-M.1–M.2 Миграция без mass wage | ✓ | `post-migrate.py` только copy + zero |
| ФТ-M.3 Bump версии + migrations | ✓ | `19.0.1.0.16` (обосновано стендом `.15`) |
| НФТ-1 Скоуп только кастом | ✓ | 6 файлов, enterprise не трогали |
| НФТ-4 i18n | ✓ | Строки `legal_vacation_days` в `es_DO.po` |
| ADR-1 A+E+guard | ✓ | |
| ADR-2 `schedule_pay` + readonly mirror | ✓ | |

---

## Алгоритмы

- **Миграция:** два последовательных `UPDATE hr_version` — сначала копирование в `legal_vacation_days` при `holidays>0` и пустом новом поле, затем обнуление `holidays`. Повторный прогон безопасен (второй раз `holidays>0` обычно нет). Массового touch `wage` / `wage_with_holidays` нет.
- **create/write guard:** на каждой записи через inherit `hr.version` в vals принудительно `holidays=0`. Любой save карточки сбрасывает enterprise sacrifice — согласовано с ADR (риск «ручной Extra Time Off» принят для типового DO; QA — граничный кейс).
- **WORK100:** ветки semi-monthly / bi-weekly / monthly читают `contract.schedule_pay`; hourly и partial days без изменения логики относительно baseline.
- **`schedule_form_pay`:** `Selection(related='schedule_pay', store=True, readonly=True)` — selection подтягивается с related-поля (стандарт Odoo 19); inverse-запись в `hr.payroll.structure.type` исключена.

---

## Статический осмотр

- Python: структура `hr_contract.py`, `hr_payslip_worked_day.py`, `post-migrate.py` — без синтаксических проблем по чтению.
- XML: `hr_contract_view.xml` — убран `schedule_form_pay`, оставлен `schedule_pay`; Vacaciones на новое поле.
- Скоуп diff минимален относительно baseline (`schedule_form_pay` related, `holidays`→`legal_vacation_days`, guard, WORK100, manifest, migration, po).

---

## Чеклисты

- **Общий** (`team/crew/codereview/CHECKLIST.md`): **18/20** применимых (пункты 1C-запросов / BSL / EXTCODE — N/A для Odoo Python).
- **Эталон 1С:** N/A.

---

## Замечания

1. **[major]** `model/hr_contract.py` — `write()` / `create()` — безусловный `vals['holidays'] = 0` на **любой** save карточки `hr.version`.
   - **Суть:** если оператор явно включит enterprise Extra Time Off (sacrifice) на той же форме и сохранит, значение не удержится — guard сильнее формулировки ФТ-2.4 про «другие точки UI».
   - **Рекомендация:** не blocker: зафиксировано в ADR (типовой DO, sacrifice выкл.). QA: опциональный негатив — попытка сохранить `holidays>0` через enterprise-поля (ожидание: сброс в 0).
2. **[minor]** `model/hr_contract.py` — `schedule_form_pay` без явного `selection=` в объявлении.
   - **Суть:** зависит от корректного related на `schedule_pay` в payroll; на практике в Odoo 19 это штатный паттерн.
   - **Рекомендация:** после `-u` smoke-read RPC: `schedule_form_pay == schedule_pay` на version.
3. **[nit]** `model/hr_payslip_worked_day.py` — verbose `_logger.info` в WORK100 (эмодзи).
   - **Суть:** шум в логах при пересчёте payslip.
   - **Рекомендация:** вне скоупа DEV-2/3 (ТЗ допускает); отдельная задача при желании.
4. **[nit]** Версия миграции `19.0.1.0.16` vs пример ТЗ `19.0.1.0.1`.
   - **Суть:** каталог migrations должен совпадать с целевой версией модуля на стенде.
   - **Рекомендация:** принято (installed `.15` → target `.16`).

---

## Зависимости (не blocker кода)

| Зависимость | Статус | Владелец |
|-------------|--------|----------|
| Restart Odoo + `sudo -u odoo … -u l10n_do_hr_payroll --stop-after-init` на `odoo19db` | **Не выполнено** (sudo) | admin |
| Колонка `legal_vacation_days` в БД / registry | Появится после `-u` | admin |
| RPC upgrade без restart (16 FAIL) | Известный диагноз dev | не оспаривается |
| Права `g+r` на залитые файлы на VM | Уже правились dev | admin проверить при ошибках Permission denied |

Deploy файлов на `/opt/odoo/custom-addons/juntoya-odoo/l10n_do_hr_payroll/` — по summary разработчика уже сделан; code review повторную rsync не требует, если checksum совпадает с зеркалом.

---

## Резолюция

**передаю QA** — блокеров по коду и расхождений с ТЗ/ADR не выявлено. Функциональная приёмка на `erp.juntoya.com` возможна **только после** admin restart + module upgrade.

**Созданы форварды:**

- [20261209_183348_DEV-2-3_CODEREVIEW-FORWARD-ADMIN-payroll-blockers-upgrade.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-2-3/20261209_183348_DEV-2-3_CODEREVIEW-FORWARD-ADMIN-payroll-blockers-upgrade.md)
- [20261209_183348_DEV-2-3_CODEREVIEW-FORWARD-QA-payroll-blockers.md](file:///Users/eskape/Documents/Cursor/JuntoYa/DEV-2-3/20261209_183348_DEV-2-3_CODEREVIEW-FORWARD-QA-payroll-blockers.md)